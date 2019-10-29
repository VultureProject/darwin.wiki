# Logs filter

## Description
Dumb filter that write the body received in a redis and/or in a file.

## Filter Code
0x4C4F4753

## Dependencies
* hiredis 0.13 or above

## Darwin configuration
Example of darwin configuration for this filter :

```json
{
    "logs_1": {
        "exec_path": "/path/to/darwin/build/darwin_logs",
        "config_file":"/path/to/conf/logs.conf",
        "output": "NONE",
        "next_filter": "",
        "nb_thread": 1,
        "log_level": "DEBUG",
        "cache_size": 0
    }
}
```
### Config file
* redis_socket_path : the redis in which the filter will write
* redis_list_name : the redis' key under which the filter will write 
* log_file_path : the log in which the filter will write


You need to precise at least either \<redis_socket_path\> and \<redis_list_name\> (will write only in a redis), or \<log_file_path\> (will write only in a file). You can precise both.



```json
{
    "redis_socket_path": "/var/sockets/redis/redis.sock",
    "redis_list_name": "logs_darwin",
    "log_file_path": "/var/log/darwin/logs.log"
}
```

## Body 
A whatever string.

**WARNING: the Flogs filter is used as a workaround to get additional context during other filters matches and as such, is not intended to get input from clients.
Although it is possible and create usages, we recommend using Flogs as a "front" filter with caution, and at least not request returns from it, as this filter is not intended to give answers !**