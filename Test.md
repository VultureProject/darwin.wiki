# Test

## Description
This filter is used for test purposes.
It is not compiled by default.

## Filter Code
0x74657374

## Dependencies

## Darwin configuration
Example of darwin configuration for this filter :

```json
{
    "filter_1": {
        "exec_path": "/path/to/darwin/build/darwin_filter",
        "config_file":"/path/to/filter.conf",
        "output": "RAW",
        "next_filter": "",
        "nb_thread": 1,
        "log_level": "DEBUG",
        "cache_size": 0
    }
}
```
### Config file 
*  redis_socket_path _(optional)_ : the redis in which the filter will stock the data
*  alert_redis_list_name _(optional)_ : the key under which the filter will stock the raised alerts in the redis
*  alert_redis_channel_name _(optional)_ : the redis channel in which the raised alerts will be publish
*  log_file_path _(optional)_ : the path in which the filter will write raised alerts

Example : 
```json
{
    "redis_socket_path": "/var/sockets/redis/redis.sock",
    "alert_redis_list_name": "darwin_alerts",
    "alert_redis_channel_name": "darwin.alerts",
    "log_file_path": "/var/log/darwin/alerts.log"
}
```

## Body 
```
[["alert_1"], ["alert_2"]]
```