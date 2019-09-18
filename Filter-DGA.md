# DGA (Domain Generation Algorithm)

## Description
The DGA filter aims to detect [Domain Generation Algorithms](https://en.wikipedia.org/wiki/Domain_generation_algorithm) used mainly for *_command and control_*

## Filter Code
0x64676164

## Dependencies
* faup, 1.5_1 or above
* tensorflow, 1.13 (FreeBSD package provided in [Vulture Repository](https://download.vultureproject.org/v4/12.0/release/))

## Darwin configuration
Example of darwin configuration for this filter :

```json
{
    "dga_1": {
        "exec_path": "/path/to/darwin/build/darwin_dga",
        "config_file":"/path/to/filter.conf",
        "output": "LOG",
        "next_filter": "",
        "nb_thread": 1,
        "log_level": "WARNING",
        "cache_size": 1000
    }
}
```
### Config file 
*  token_map_path : full path to the *.csv* file making the correspondence between the characters found in the domain and a token
*  model_path : full path to the *.pb* file representing the IA model (Tensorflow model)
*  max_tokens (optional) : max number of tokens to take into account when tokenizing domain name (see *token_map_path*)

Example : 
```json
{
    "model_path": "/home/darwin/conf/fdga/model.pb",
    "token_map_path": "/home/darwin/conf/fdga/tokens.csv",
    "max_tokens": 150
}
```

## Body 
```
[
    ["<domain1>"],
    ["<domain2>"],
    ...
]
```

### Example 
Here is an example of a body:
```json
[
    ["intgmxdeadnxuyla.com"],
    ["google.com"],
    ["www.advens.fr"]
]
```

## Results
if **output** is set to LOGS:
```json
{"evt_id": <uuid>, "time": "<ISO8601>", "filter": "dga", "domain": "<domain>", "dga_prob": <certitude>}
```