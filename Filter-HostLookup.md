# Filter Name

## Description
Detect if a received entry is in a malicious database.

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
*  database : file describing the malicious entries
*  db_type _(optional)_: the database type, either `text`, `rsyslog` or `json`. _Default is `text`_.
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

Text Database example : 
```
bad_host_1
  bad_host_2

bad_host_3  
```

JSON Database example : 
```json
{
    "feed_name": "suspicious_hosts",
    "data": [
        {"entry": "bad_host_1", "score": 42},
        {"entry": "bad_host_2", "score": 100},
        {"entry": "bad_host_3"}
    ]
}
```

Rsyslog Database example:

_Please follow [this documentation](https://www.rsyslog.com/doc/master/configuration/lookup_tables.html) to learn more about this database format._

_Note:_
- _Default score is 100. If not provided or not between 0 and 100 default will be used._
- _If not `feed_name`, `data` or valid entry is provided the filter will stop._
- _For the `text` databases the feed name is the file name without extension (for backward compatibility)._

## Body 
```
[ 
   [<entry>], [..] 
]
```
Where <entry> is a string.

### Example 
Here is an example of a body:
```json
[ 
   ["good_host_1"], ["bad_host_2"] 
]
```

## Results
Send back a certitude between 0 and 100 corresponding to the score associated to the entry.
A score equal to 0 should mean the entry sent is not in the database.
For example we can have [0, 100] for the body given above.

The raised alert will be in the following JSON format:
```
{
  "evt_id": "<uuid>",
  "time": "<ISO8601>",
  "filter": "hostlookup",
  "entry": "<entry>",
  "feed": "<feed_name>",
  "certitude": <certitude>
}
```

## Alert Details
```
"details": {
    "feed": "<the_threat_intell_feed_name>",
    "description": "<threat_description>"
}
```