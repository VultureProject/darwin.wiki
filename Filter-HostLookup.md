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
*  database : a path to a test file describing the trusted hosts, each line correspond to a host.

Example : 
```json
{
    "database": "/path/to/database.txt",
}
```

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