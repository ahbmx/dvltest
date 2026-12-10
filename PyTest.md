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
