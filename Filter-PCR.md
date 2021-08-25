# PCR filter

## Description
It's a filter that will calculate the Producer-Consumer Ratio (PCR) of the given data.

## Filter Code
0x70637261

## Dependencies
* armadillo 9.400 or above

## Darwin configuration
Example of darwin configuration for this filter :

```json
{
    "pcr_1": {
        "exec_path": "/root/darwin/build/darwin_pcr",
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
   [<nb bytes received>, <nb bytes sent>], 
   [..] 
]
```
Each array provided need **more than 10 lines** of data.

### Example 
Here is an example of a body:
```json
[ 
   [10282227293, 52683902216], 
   [19620079291, 5131482382], 
   [30148934692, 5228492013], 
   [33288635755, 4177153003], 
   [26201336290, 2873029770], 
   [25934833395, 81925294340]
]
```

## Results
The filter sends back no certitute but fills the body response with as much numbers (ratio) as there are pairs in the input.

### Example 
Here is an example of a body response (using the input given above):
```json
[
    0.6734044994291631,
    -0.5853609198648967,
    -0.7044164881409512,
    -0.7770150774093574,
    -0.8023668159043602,
    0.5191024906123063
]
```


## Alert Details

No alert is risen in this filter.