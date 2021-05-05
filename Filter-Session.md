# Session

## Description
This filter is used to validate the pressence of a session token in a Redis server, it is used in [Vulture](https://www.vultureproject.org/) to validate authenticated sessions.

## Filter Code
0x73657373

## Dependencies
* hiredis 0.13 or above

## Darwin configuration
Example of darwin configuration for this filter:

```json
{
    "session_1": {
        "exec_path": "/path/to/darwin/build/darwin_fsession",
        "config_file":"/path/to/fsession.conf",
        "output": "LOG",
        "next_filter": "",
        "nb_thread": 1,
        "log_level": "DEBUG",
        "cache_size": 0
    }
}
```
### Config file 
*  redis_socket_path : the redis's socket 

Example : 
```json
{
   "redis_socket_path": "/var/sockets/redis/redis.sock",
}
```

## Body 
The parameters are the following:
- **token** [*string*]: the token to validate (**must** be 64 characters)
- **repo_ids** [*string*]: a list of repo(s) to validate the token against, in the form "<repo1_id>;<repo2-id>..."
- **expiration** [*number or string*] (facultative): the expiration value to (re)set the token key to. Expiration won't be changed if the value is not provided. Must be a positive integer.
```
_body to send_
["token",
 "repo_ids",
 expiration
 ...]
```

### Example 
Here is an example of 3 valid bodies and 3 invalid ones:
```json
[
    ["1234567890123456789012345678901234567890123456789012345678901234", "1;3"],
    ["1234567890123456789012345678901234567890123456789012345678901234", "2", 300],
    ["1234567890123456789012345678901234567890123456789012345678901234", "3", "50"],
    ["123456789012345678901234567890123456789012345678901234567890", "3"],
    ["1234567890123456789012345678901234567890123456789012345678901234", "3", "wrong"],
    ["1234567890123456789012345678901234567890123456789012345678901234", "3", "-3.14"],
]
```

## Results
The filter can return 3 different values:
- **101**: there is an error in the token length, one of the parameter type, or the validity of the expiration key
- **0**: the filter didn't match on any repository for this token
- **1**: the filter did match for at least one of the repos on this token

### Example
Corresponding to the previous message, and supposing there is a match on token '1234567890123456789012345678901234567890123456789012345678901234' and repos 1 and 3:
```json
[1, 0, 1, 101, 101, 101]
```