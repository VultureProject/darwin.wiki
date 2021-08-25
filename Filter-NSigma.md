# Anomaly filter

## Description
This filter filters input data to remove spikes and all data that is more than `n` times the standard variation of the dataset. 

## Filter Code
0x6e736967

## Dependencies
* armadillo 9.400 or above

## Darwin configuration
Example of darwin configuration for this filter :

```json
{
    "nsigma_1": {
        "exec_path": "/root/darwin/build/darwin_nsigma",
        "config_file":"",
        "output": "RAW",
        "next_filter": "",
        "nb_thread": 1,
        "log_level": "DEBUG",
        "cache_size": 0
    }
}
```
### Config file 
*  redis_socket_path _(optional)_ : the redis in which the filter will store the data
*  alert_redis_list_name _(optional)_ : the key under which the filter will store the raised alerts in the redis
*  alert_redis_channel_name _(optional)_ : the redis channel in which the raised alerts will be publish
*  log_file_path _(optional)_ : the path in which the filter will write it's results 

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
[ 
   <number>,
   <number>,
   <number>
]
```

### Example 
Here is an example of a body:
```json
[ 
    5,
    7,
    12,
    6,
    7,
    8,
    4,
    5
]
```

## Results
The filter sends back no certitute but fills the body response with the input without the filtered values

```json
[ 
    5,
    7,
    6,
    7,
    8,
    4,
    5
]
```

## Alert Details
```
"<error Message>"
```