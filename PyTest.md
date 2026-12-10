```python
import os
from datetime import datetime, timezone
import PyU4V
from PyU4V.utils import performance_constants as pc

def ms_to_utc(ms):
    return datetime.fromtimestamp(int(ms) / 1000, tz=timezone.utc).isoformat()

def probe(label, ip):
    conn = PyU4V.U4VConn(
        username=os.environ[f"{label}_USER"],
        password=os.environ[f"{label}_PASS"],
        server_ip=ip, port=8443,
        verify=os.environ.get("U4V_CA", False),  # path to CA bundle, or False for lab only
    )
    print(f"== {label} ({ip}) ==")
    for a in conn.performance.get_array_keys():
        fa, la = a[pc.FA_DATE], a[pc.LA_DATE]
        days = (int(la) - int(fa)) / pc.ONE_HOUR / 24
        print(f"  array {a[pc.SYMM_ID]}: first {ms_to_utc(fa)}  "
              f"last {ms_to_utc(la)}  span {days:.1f} days")
    conn.close_session()

probe("UNI1", os.environ["UNI1_IP"])
probe("UNI2", os.environ["UNI2_IP"])
```
* [Dell Unisphere REST API documentation](https://developer.dell.com/apis/4458?utm_source=chatgpt.com)



```python
import os
from datetime import datetime, timedelta, timezone
import PyU4V
from PyU4V.utils import performance_constants as pc

conn = PyU4V.U4VConn(
    username=os.environ["UNI1_USER"], password=os.environ["UNI1_PASS"],
    server_ip=os.environ["UNI1_IP"], port=8443,
    verify=os.environ.get("U4V_CA", False),
)
end = datetime.now(timezone.utc)
start = end - timedelta(days=400)          # well past the 15-day window
ms = lambda d: str(int(d.timestamp() * 1000))

resp = conn.performance.get_array_stats(
    metrics=["PercentSubscribedCapacity"],
    start_time=ms(start), end_time=ms(end),
)
rows = resp["result"]
print("rows returned:", len(rows))
if rows:
    print("first:", rows[0]); print("last:", rows[-1])
conn.close_session()
```



```python
"""Pull Array-category performance metrics (Maximum) from Unisphere for PowerMax,
keep one row per day at 00:00:00 local time, and load them into PostgreSQL
through pandas DataFrames. Built to feed Grafana.

Each Symmetrix ID in the lists below gets its own U4VConn (array_id is set per
connection). Fetching runs in calendar-month chunks (UTC), and each chunk is
filtered to the 00:00:00 sample in LOCAL_TZ.

Connection details are variables at the top of this file. Their values come
from environment variables of the same name, so passwords stay out of the
file. You can also hard-code them there if you prefer.
"""
import os
from datetime import datetime, timedelta, timezone
from zoneinfo import ZoneInfo

import pandas as pd
from sqlalchemy import create_engine, text
from sqlalchemy.engine import URL

import PyU4V
from PyU4V.utils import performance_constants as pc


# ---------------------------------------------------------------------------
# Unisphere connection variables
# ---------------------------------------------------------------------------

UNI1_IP = os.environ.get("UNI1_IP", "")
UNI1_USER = os.environ.get("UNI1_USER", "")
UNI1_PASS = os.environ.get("UNI1_PASS", "")

UNI2_IP = os.environ.get("UNI2_IP", "")
UNI2_USER = os.environ.get("UNI2_USER", "")
UNI2_PASS = os.environ.get("UNI2_PASS", "")

U4V_PORT = 8443
U4V_CA = os.environ.get("U4V_CA")          # CA bundle path; None = verify off (lab only)

# Symmetrix IDs to pull, per Unisphere server. Each ID becomes array_id in U4VConn.
UNI1_ARRAYS = [
    "000197800123",
    # "000197800124",
]
UNI2_ARRAYS = [
    "000197800456",
    # "000197800457",
]


# ---------------------------------------------------------------------------
# PostgreSQL connection variables
# ---------------------------------------------------------------------------

PG_HOST = os.environ.get("PG_HOST", "localhost")
PG_PORT = int(os.environ.get("PG_PORT", "5432"))
PG_DB = os.environ.get("PG_DB", "perf")
PG_USER = os.environ.get("PG_USER", "")
PG_PASS = os.environ.get("PG_PASS", "")


# ---------------------------------------------------------------------------
# Export settings
# ---------------------------------------------------------------------------

# Array-category metrics to export. Names must match Unisphere's metric names;
# the script checks them against each server before pulling.
METRICS = [
    "PercentSubscribedCapacity",
    "SubscribedCapacityTB",
    "AllocatedCapacityTB",
    "PercentEffectiveUsedCapacity",
]

DATA_FORMAT = pc.MAXIMUM          # 'Maximum' instead of the library default 'Average'
TABLE = "array_capacity_daily"
KEY_COLS = ["unisphere", "array_id", "sample_date"]
LOCAL_TZ = ZoneInfo(os.environ.get("EXPORT_TZ", "America/Guatemala"))

# Each server: its label, connection variables, and the arrays it holds.
SERVERS = [
    {"label": "UNI1", "ip": UNI1_IP, "user": UNI1_USER, "password": UNI1_PASS,
     "arrays": UNI1_ARRAYS},
    {"label": "UNI2", "ip": UNI2_IP, "user": UNI2_USER, "password": UNI2_PASS,
     "arrays": UNI2_ARRAYS},
]


# ---------------------------------------------------------------------------
# Fetching from Unisphere
# ---------------------------------------------------------------------------

def month_chunks(start, end):
    """Yield (chunk_start, chunk_end) datetimes, calendar months, end exclusive."""
    cur = start.replace(day=1, hour=0, minute=0, second=0, microsecond=0)
    while cur < end:
        nxt = (cur.replace(day=28) + timedelta(days=4)).replace(day=1)
        yield max(cur, start), min(nxt, end)
        cur = nxt


def to_ms(dt):
    return str(int(dt.timestamp() * 1000))


def validate_metrics(perf, metrics):
    """Raise if any configured metric is not valid on this server."""
    valid = set(perf.get_performance_metrics_list(pc.ARRAY))
    invalid = [m for m in metrics if m not in valid]
    if invalid:
        raise ValueError(f"Metrics not valid for the Array category: {invalid}")


def fetch_raw_rows(perf, array_id, start, end):
    """Return every result row for one array across all month chunks."""
    rows = []
    for cs, ce in month_chunks(start, end):
        resp = perf.get_array_stats(
            metrics=METRICS,
            array_id=array_id,
            data_format=DATA_FORMAT,
            start_time=to_ms(cs),
            end_time=to_ms(ce - timedelta(milliseconds=1)),
        )
        rows.extend(resp.get("result", []))
    return rows


# ---------------------------------------------------------------------------
# DataFrame shaping
# ---------------------------------------------------------------------------

def rows_to_daily(rows, unisphere, array_id, tz=LOCAL_TZ):
    """Turn raw Unisphere rows into a DataFrame with one row per date.

    Keeps only the sample whose local time is exactly 00:00:00. If a date has
    more than one such sample, the first one is kept.
    """
    cols = ["timestamp"] + METRICS
    columns = ["unisphere", "array_id", "sample_date", "sample_ts"] + [m.lower() for m in METRICS]
    if not rows:
        return pd.DataFrame(columns=columns)

    df = pd.DataFrame(rows).reindex(columns=cols)
    df["timestamp"] = pd.to_numeric(df["timestamp"])
    ts_local = (pd.to_datetime(df["timestamp"], unit="ms", utc=True)
                  .dt.tz_convert(tz))

    midnight = (ts_local.dt.hour == 0) & (ts_local.dt.minute == 0) & (ts_local.dt.second == 0)
    df = df[midnight.values].copy()
    ts_local = ts_local[midnight.values]

    out = pd.DataFrame({
        "unisphere": unisphere,
        "array_id": array_id,
        "sample_date": ts_local.dt.date.values,
    })
    out["sample_ts"] = ts_local.reset_index(drop=True)  # keep tz-aware
    for m in METRICS:
        out[m.lower()] = pd.to_numeric(df[m].values, errors="coerce")

    out = out.drop_duplicates(subset=["unisphere", "array_id", "sample_date"], keep="first")
    return out.reset_index(drop=True)[columns]


# ---------------------------------------------------------------------------
# PostgreSQL
# ---------------------------------------------------------------------------

def get_engine():
    url = URL.create(
        "postgresql+psycopg2",
        username=PG_USER,
        password=PG_PASS,
        host=PG_HOST,
        port=PG_PORT,
        database=PG_DB,
    )
    return create_engine(url)


def ensure_table(engine, table=TABLE):
    metric_cols = ",\n  ".join(f'"{m.lower()}" double precision' for m in METRICS)
    ddl = f'''
    CREATE TABLE IF NOT EXISTS "{table}" (
      unisphere  text        NOT NULL,
      array_id   text        NOT NULL,
      sample_date date       NOT NULL,
      sample_ts  timestamptz NOT NULL,
      {metric_cols},
      PRIMARY KEY (unisphere, array_id, sample_date)
    )'''
    with engine.begin() as conn:
        conn.execute(text(ddl))


def send_to_postgres(df, engine, table=TABLE):
    """Upsert a daily DataFrame into PostgreSQL. Re-running is safe: existing
    (unisphere, array_id, sample_date) rows are updated, not duplicated."""
    if df.empty:
        return 0
    ensure_table(engine, table)

    staging = f"{table}_staging"
    df.to_sql(staging, engine, if_exists="replace", index=False)

    cols = list(df.columns)
    col_list = ", ".join(f'"{c}"' for c in cols)
    key_list = ", ".join(f'"{k}"' for k in KEY_COLS)
    update_list = ", ".join(f'"{c}" = EXCLUDED."{c}"' for c in cols if c not in KEY_COLS)
    upsert = (f'INSERT INTO "{table}" ({col_list}) '
              f'SELECT {col_list} FROM "{staging}" '
              f'ON CONFLICT ({key_list}) DO UPDATE SET {update_list}')
    with engine.begin() as conn:
        conn.execute(text(upsert))
        conn.execute(text(f'DROP TABLE IF EXISTS "{staging}"'))
    return len(df)


def create_indexes(engine, table=TABLE):
    """Indexes for Grafana time-range and per-array queries. The primary key
    already covers (unisphere, array_id, sample_date)."""
    stmts = [
        f'CREATE INDEX IF NOT EXISTS idx_{table}_sample_ts '
        f'ON "{table}" (sample_ts)',
        f'CREATE INDEX IF NOT EXISTS idx_{table}_array_ts '
        f'ON "{table}" (array_id, sample_ts)',
    ]
    with engine.begin() as conn:
        for s in stmts:
            conn.execute(text(s))


# ---------------------------------------------------------------------------
# Main
# ---------------------------------------------------------------------------

def run_array(label, ip, user, password, array_id, start, end, ca):
    """Open a U4VConn for one Symmetrix ID and return its daily rows."""
    conn = PyU4V.U4VConn(username=user, password=password, server_ip=ip,
                         port=U4V_PORT, verify=ca or False, array_id=array_id)
    try:
        perf = conn.performance
        validate_metrics(perf, METRICS)
        rows = fetch_raw_rows(perf, array_id, start, end)
        daily = rows_to_daily(rows, label, array_id)
        print(f"[{label}] {array_id}: {len(rows)} raw samples -> {len(daily)} daily rows")
        return daily
    finally:
        conn.close_session()


def main():
    now = datetime.now(timezone.utc).replace(microsecond=0)
    start = (datetime.strptime(os.environ["EXPORT_START"], "%Y-%m-%d").replace(tzinfo=timezone.utc)
             if os.environ.get("EXPORT_START") else now - timedelta(days=400))
    end = (datetime.strptime(os.environ["EXPORT_END"], "%Y-%m-%d").replace(tzinfo=timezone.utc)
           if os.environ.get("EXPORT_END") else now)

    engine = get_engine()
    for server in SERVERS:
        if not server["ip"] or not server["arrays"]:
            continue
        frames = []
        for array_id in server["arrays"]:
            frames.append(run_array(server["label"], server["ip"], server["user"],
                                    server["password"], array_id, start, end, U4V_CA))
        df = pd.concat(frames, ignore_index=True)
        n = send_to_postgres(df, engine)
        print(f"[{server['label']}] upserted {n} rows into {TABLE}")

    create_indexes(engine)
    print("indexes ensured")


if __name__ == "__main__":
    main()
```



```python
#!/usr/bin/env python3
"""Pretty-print every performance metric PyU4V knows about, grouped by category,
with a colour per category.

Reads the static map shipped with PyU4V (PyU4V/utils/performance_category_map.py),
so no Unisphere connection is needed.

Usage:
  python3 list_pyu4v_metrics.py                    # everything
  python3 list_pyu4v_metrics.py --kpi              # KPI metrics only
  python3 list_pyu4v_metrics.py --category ARRAY SRP
  python3 list_pyu4v_metrics.py --search capacity  # metrics whose name contains the text
  python3 list_pyu4v_metrics.py --no-color > metrics.txt
"""
import argparse
import os
import shutil
import sys

from PyU4V.utils.performance_category_map import performance_data

# One colour per category, cycling through this palette (ANSI SGR codes).
PALETTE = [
    "31", "32", "33", "34", "35", "36",       # red green yellow blue magenta cyan
    "91", "92", "93", "94", "95", "96",       # bright versions
    "38;5;208", "38;5;141", "38;5;45", "38;5;214", "38;5;118", "38;5;205",
]
RESET = "\033[0m"


class Painter:
    """Wraps text in ANSI codes. `code` is an SGR number such as "31" or "1;32"."""

    def __init__(self, enabled):
        self.enabled = enabled

    def paint(self, text, code=None, bold=False):
        if not self.enabled:
            return text
        sgr = []
        if bold:
            sgr.append("1")
        if code:
            sgr.append(code)
        if not sgr:
            return text
        return f"\033[{';'.join(sgr)}m{text}{RESET}"


def colour_for(index):
    return PALETTE[index % len(PALETTE)]


def capabilities(entry):
    flags = []
    if entry.get("real_time"):
        flags.append("realtime")
    if entry.get("diagnostics"):
        flags.append("diagnostic")
    if entry.get("thresholds"):
        flags.append("thresholds")
    if entry.get("can_alert"):
        flags.append("alerts")
    return ", ".join(flags) if flags else "-"


def print_metrics(paint, categories, kpi_only, search):
    width = shutil.get_terminal_size((100, 20)).columns
    total_shown = 0

    for idx, (key, entry) in enumerate(categories):
        code = colour_for(idx)
        metrics = entry.get("metrics_all", [])
        kpi = set(entry.get("metrics_kpi", []))
        if kpi_only:
            metrics = [m for m in metrics if m in kpi]
        if search:
            metrics = [m for m in metrics if search.lower() in m.lower()]
        if not metrics:
            continue
        total_shown += len(metrics)

        title = f"{entry.get('category', key)}  ({key})"
        bar = "=" * max(len(title) + 4, 40)
        print(paint.paint(bar, code, bold=True))
        print(paint.paint(f"  {title}", code, bold=True))
        print(paint.paint(bar, code, bold=True))
        print(paint.paint(
            f"  {len(metrics)} metrics, {len(kpi)} KPI  |  {capabilities(entry)}",
            "2"))

        # Lay the metric names out in columns.
        col_w = max(len(m) for m in metrics) + 4
        cols = max(1, (width - 4) // col_w)
        for i in range(0, len(metrics), cols):
            row = metrics[i:i + cols]
            line = "  "
            for m in row:
                mark = "*" if m in kpi else " "
                cell = f"{mark} {m}".ljust(col_w)
                line += paint.paint(cell, code, bold=(mark == "*"))
            print(line.rstrip())
        print()

    return total_shown


def main():
    parser = argparse.ArgumentParser(description=__doc__,
                                     formatter_class=argparse.RawDescriptionHelpFormatter)
    parser.add_argument("--category", nargs="+", metavar="KEY",
                        help="only these category keys, e.g. ARRAY SRP")
    parser.add_argument("--kpi", action="store_true", help="KPI metrics only (marked * below)")
    parser.add_argument("--search", metavar="TEXT", help="only metrics containing TEXT")
    parser.add_argument("--no-color", action="store_true", help="plain output")
    args = parser.parse_args()

    use_color = not args.no_color and sys.stdout.isatty() and "NO_COLOR" not in os.environ
    paint = Painter(use_color)

    keys = list(performance_data.keys())
    if args.category:
        wanted = [c.upper() for c in args.category]
        unknown = [c for c in wanted if c not in performance_data]
        if unknown:
            parser.error(f"unknown category: {', '.join(unknown)}. "
                         f"Valid: {', '.join(keys)}")
        keys = wanted

    categories = [(k, performance_data[k]) for k in keys]
    total_metrics = sum(len(e.get("metrics_all", [])) for _, e in categories)
    total_kpi = sum(len(e.get("metrics_kpi", [])) for _, e in categories)

    print(paint.paint("PyU4V performance metrics", bold=True))
    print(paint.paint(
        f"{len(categories)} categor{'y' if len(categories) == 1 else 'ies'}, "
        f"{total_metrics} metrics, {total_kpi} KPI   (* = KPI)", "2"))
    print()

    shown = print_metrics(paint, categories, args.kpi, args.search)
    if shown == 0:
        print("No metrics matched the filters.")


if __name__ == "__main__":
    main()
```
