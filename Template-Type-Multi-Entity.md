Description
===========

Creates a single Grafana dashboard involving all matching entities. Use this type of dashboard to show graphs consisting of metrics from multiple entities.

'id' and 'title' attributes are static.

**Supported Metric Types:**  
* Simple
* Complex
* Complex Multi Entity

**JSON**  
```json
{
  "type": "MultiEntity",
  "tags": [],
  "user": "guest",
  "group": "guest",
  "dashboard": {
    ...
  }
}
```

**Examples:**  


