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
