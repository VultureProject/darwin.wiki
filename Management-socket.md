A UNIX socket is available for runtime administration `/var/run/darwin/socket/darwin.sock`. For now, it allows the following commands:

#### Monitoring

Can be used at any time to get monitoring information from all the currently working filters.

Request:

```json
{
  "type": "monitor"
}
```

Response example:

```json
{
  "logs_1": {
    "status": "running",
    "connections": 0,
    "received": 0,
    "entryErrors": 0,
    "matches": 0,
    "failures": 0,
    "proc_stats": {
      "memory_percent": 0.24425256572322326,
      "cpu_percent": 0.0
    }
  },
  "session_1": {"status": "error"},
  "content_inspection_1": {"status": "error"}
}
```
Here *logs_1* works correctly, but *session_1* and *content_inspection_1* are not running.

Valid values for **status** are *starting*, *configuring*, *running* and stopping.

When a filter runs normally, the monitor shall return its statistics, the *proc_stats* fields can be customized to query specific/additional fields during the call.

Example request with custom *proc_stats*:
```json
{
  "type": "monitor",
  "proc_stats": ["username", "pid", "ppid"]
}
```

And the answer:
```json
{
  "logs_1": {
    "status": "running",
    "connections": 0,
    "received": 0,
    "entryErrors": 0,
    "matches": 0,
    "failures": 0,
    "proc_stats": {
      "pid": 5593,
      "username": "root",
      "ppid": 1
    }
  },
  "session_1": {"status": "error"},
  "content_inspection_1": {"status": "error"}}
```

#### Filters Update

*SHOULD* be used to reload configuration of some filters; to do so, please rewrite the configuration file first.

Also updates the configuration of the stats reporter.

Request:

```json
{
  "type": "update_filters",
  "filters": [
    "hostlookup_1",
    "logs_1"
  ]
}
``` 

Response (*only sent when update is finished, it may take a few moments*):

*Success:*

```json
{
  "status": "OK"
}
```

*Failure:*

```json
{
  "status": "KO",
  "errors": [
    {"filter": "logs_1", "error": "PID file not accessible"}
  ]
}
```