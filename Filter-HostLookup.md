# Filter Name

## Description
Detect if a received host is in a trusted database

## Filter Code
0x66726570

## Dependencies
No dependencies

## Darwin configuration
Example of darwin configuration for this filter :

```json
{
    "hostlookup_1": {
        "exec_path": "/path/to/darwin/build/darwin_hostlookup",
        "config_file":"/path/to/fhostlookup.conf",
        "output": "LOG",
        "next_filter": "",
        "nb_thread": 1,
        "log_level": "DEBUG",
        "cache_size": 0
    }
}
```
### Config file 
*  database : file describing the trusted hosts, 
   *  Each line correspond to a host
   *  All endlines accepted (LF, CR, CRLF)
   *  Tabs, blank lines and blanck spaces ignored
*  redis_socket_path _(optional)_ : the redis in which the filter will stock the data
*  alert_redis_list_name _(optional)_ : the key under which the filter will stock the raised alerts in the redis
*  alert_redis_channel_name _(optional)_ : the redis channel in which the raised alerts will be publish
*  log_file_path _(optional)_ : the path in which the filter will write raised alerts

Example:
```json
{
    "database": "/path/to/database.txt",
    "redis_socket_path": "/var/sockets/redis/redis.sock",
    "alert_redis_list_name": "darwin_alerts",
    "alert_redis_channel_name": "darwin.alerts",
    "log_file_path": "/var/log/darwin/alerts.log"
}
```

Database example : 
```
host1
host2
   host3
 host  4
```
Will produce this list of trusted hosts : ["host1", "host2", "host3", "host4"]

## Body 
```
[ 
   [<host>], [..] 
]
```
Where <host> is a string.

### Example 
Here is an example of a body:
```json
[ 
   ["host_1"], ["host_2"] 
]
```

## Results
Send back certitude 0 or 100. 100 for trusted host found in the database, 0 else. For example we can have [0, 100] for the body precised upside.


if **output** is set to LOGS:
```
{"evt_id": <uuid>, "time": "<ISO8601>", "filter": "hostlookup", "host": "<domain>", "certitude": <certitude>}
```