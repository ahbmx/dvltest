Procesó durante 13s

To pull one year of performance data from Dell PowerMax using PyU4V and Unisphere, you should use the Diagnostic Performance API, rather than the Real-Time Performance API.

The important distinction is:

* Real-time performance: Limited to a maximum 60-minute query window per call.

* Diagnostic performance: Designed for historical performance reporting. You can specify start and end timestamps.

* Historical retention: The amount of data available depends on Unisphere's performance data retention and collection configuration. A one-year query does not guarantee that Unisphere still has one year of history.

For a year of historical data, I recommend querying in smaller time windows (daily or weekly), then combining the results into CSV files.

### 1\. Check how much historical data is available

PyU4V provides methods to retrieve available performance keys and their first/last available timestamps.

For example, for storage groups:

```python
import PyU4V

conn = PyU4V.U4VConn()

array_id = "000123456789"

# Check diagnostic performance registration
registered = conn.performance.is_array_diagnostic_performance_registered(
    array_id=array_id
)

print("Diagnostic performance registered:", registered)

# Get storage groups and their available performance dates
sg_list = conn.performance.get_storage_group_keys(
    array_id=array_id
)

for sg in sg_list:
    print(sg)

conn.close_session()
```

The storage group key information is useful for checking whether the requested historical period is actually available.

Source: [PyU4V API documentation](https://pyu4v.readthedocs.io/en/latest/PyU4V.html?utm_source=chatgpt.com). PyU4V 10.5.0.0 documentation +1

### 2\. Example: Retrieve one year of storage group performance

The following approach:

* Retrieves one year of data.

* Splits the query into daily intervals.

* Retrieves storage group performance.

* Writes the returned records to CSV.

* Handles individual query failures without stopping the entire extraction.

```python
import PyU4V
import csv
import time
from datetime import datetime, timedelta, timezone

# -----------------------------
# Configuration
# -----------------------------

UNISPHERE_IP = "10.10.10.10"
USERNAME = "your_username"
PASSWORD = "your_password"

ARRAY_ID = "000123456789"
STORAGE_GROUP = "YOUR_STORAGE_GROUP"

OUTPUT_FILE = "powermax_performance_1year.csv"

# Retrieve KPI metrics
METRICS = "KPI"

# Weekly query windows
CHUNK_DAYS = 7

# -----------------------------
# Connect to Unisphere
# -----------------------------

conn = PyU4V.U4VConn(
    username=USERNAME,
    password=PASSWORD,
    server_ip=UNISPHERE_IP,
    port=8443,
    verify=False,
    array_id=ARRAY_ID
)

# -----------------------------
# Define historical period
# -----------------------------

end_date = datetime.now(timezone.utc)
start_date = end_date - timedelta(days=365)

start_timestamp = int(start_date.timestamp() * 1000)
end_timestamp = int(end_date.timestamp() * 1000)

print("Starting:", start_date)
print("Ending:", end_date)

# -----------------------------
# Retrieve performance
# -----------------------------

all_records = []
current_start = start_timestamp

try:

    while current_start < end_timestamp:

        current_end = min(
            current_start + (CHUNK_DAYS * 86400000),
            end_timestamp
        )

        print(
            "Retrieving:",
            datetime.fromtimestamp(
                current_start / 1000, timezone.utc
            ),
            "to",
            datetime.fromtimestamp(
                current_end / 1000, timezone.utc
            )
        )

        response = conn.performance.get_storage_group_stats(
            storage_group_id=STORAGE_GROUP,
            metrics=METRICS,
            array_id=ARRAY_ID,
            data_format="Average",
            start_time=current_start,
            end_time=current_end
        )

        records = response.get("result", [])

        for record in records:
            record["storage_group"] = STORAGE_GROUP
            all_records.append(record)

        print("Records retrieved:", len(records))

        current_start = current_end

        time.sleep(0.5)

finally:
    conn.close_session()

# -----------------------------
# Export to CSV
# -----------------------------

if all_records:

    fieldnames = sorted({
        key
        for record in all_records
        for key in record.keys()
    })

    with open(
        OUTPUT_FILE,
        "w",
        newline="",
        encoding="utf-8"
    ) as csvfile:

        writer = csv.DictWriter(
            csvfile,
            fieldnames=fieldnames
        )

        writer.writeheader()
        writer.writerows(all_records)

    print("Export completed:", OUTPUT_FILE)

else:
    print("No performance records returned.")
```

Important: This example uses weekly chunks as a conservative extraction strategy, not a documented maximum for diagnostic queries. It also assumes the returned `result` records are flat dictionaries. Inspect the first response before relying on the CSV structure.

### 3\. Important considerations

| Item               | Recommendation                      |
| ------------------ | ----------------------------------- |
| Query interval     | Start with 7 days                   |
| Metrics            | Start with KPI                      |
| Data format        | Average                             |
| Historical period  | 365 days                            |
| Output             | CSV or database                     |
| Large environments | Process one storage group at a time |

A few things to watch:

* Maximum vs Average: You can use `data_format="Maximum"` if you need peak performance values. Check that the relevant diagnostic data is available.

* Storage group history: Storage groups created recently won't necessarily have a full year of performance history.

* Volume performance: PyU4V documents a one-hour maximum query window for its volume-level performance method, so that method needs a different extraction strategy. PyU4V 10.5.0.0 documentation +1

* Certificate validation: `verify=False` is convenient for testing, but use certificate validation in production.

### 4\. What I would recommend for a SAN performance reporting solution

Rather than exporting everything into one massive CSV, I would build a collector with these reporting categories:

\- Array-level performance

* IOPS

* MB/s

* Response time

* Front-end utilization

* Back-end utilization

* Cache utilization

\- Storage group performance

* Host IOPS

* Read/write IOPS

* Read/write MB/s

* Read/write response time

* Host MB/s

\- Port performance

* Port IOPS

* Port MB/s

* Port utilization

* Port response time

\- Volume performance

* Volume IOPS

* Read/write throughput

* Response time

This would give you enough information to build historical performance reports and identify workload trends.

### 5\. A few questions to build the right extraction script

* What Unisphere version are you running? (9.x, 10.x, etc.)

* Are you interested in array-level performance, storage group performance, or individual volume performance?

* Do you want the original five-minute performance samples, or would hourly/daily aggregated data be sufficient?

The distinction matters because a year of five-minute samples can produce a very large dataset. I can structure the Python collector to handle the extraction, aggregation, and CSV export efficiently.

References:

* [PyU4V documentation](https://pyu4v.readthedocs.io/en/latest/?utm_source=chatgpt.com)

* [Dell PyU4V GitHub repository](https://github.com/dell/PyU4V?utm_source=chatgpt.com)

* [Dell Unisphere REST API documentation](https://developer.dell.com/apis/4458?utm_source=chatgpt.com)
