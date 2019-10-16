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
  "hostlookup_1": {"status": "running"},
  "logs_1": null
}
```
Here *hostlookup_1* works correctly, but *logs_1* is not running.

Valid values for **status** are *starting*, *configuring* and *running*.

#### Filters Update

*SHOULD* be used to reload configuration of some filters; to do so, please rewrite the configuration file first.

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