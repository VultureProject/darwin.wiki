# Yara Scan

## Description
This filter launches a [yara](https://github.com/VirusTotal/yara/tree/master/libyara) scan of the data given, and returns either 0 or 100 if there is a match or no (additional information, such as rule name and associated tags, are written to logs if the next_filter is set to a log filter).

## Filter Code
0x79617261

## Dependencies
* libyara, 3.9.0 or above

## Darwin configuration
Example of darwin configuration for this filter :

```json
{
    "yara_scan_1": {
        "exec_path": "/path/to/darwin/build/darwin_scan_yara",
        "config_file":"/path/to/filter.conf",
        "output": "LOG",
        "next_filter": "{your_log_filter_name}",
        "nb_thread": 1,
        "log_level": "WARNING",
        "cache_size": 0
    }
}
```
### Config file 
*  **rule_file_list** [string list] : list of fullpath to [valid yara rule files](https://yara.readthedocs.io/en/v3.9.0/writingrules.html) to include in the yara compiler.
*  **fastmode** [boolean] (optional) : tells yara lib whether to continue scanning for a rule if a match has been found, can speed up scanning but will not match rules with count conditions.
*  **timeout** [positive integer] (optional) : sets a scanning timeout in seconds, 0 (zero) means no timeout (and potential seconds or tens of seconds of scanning for huge rulefiles).

Example : 
```json
{
    "rule_file_list": ["/full/path/to/first/rule/file", "/gull/path/to/second/rule/file", ...],
    "fastmode": true,
    "timeout": 0
}
```

## Body
The currently allowed format for data is in base64, the input should be valid in this regard or the filter will return a certitude of 101 to indicate an error.
```
["data_1",
 "data_2",
 "data_3",
 "wrong_data"
 ...]
```

### Example 
Here is an example of a body:
```json
["ZGFyd2lu",
 "SGVsbG8gdGhlcmUgbWlzdGVyICE=",
 "VGhlc2UgYXJlbid0IHRoZSBkcm9pZHMgeW91J3JlIGxvb2tpbmcgZm9y",
 "this is obviously not valid...",
 ...]
```

## Results
[certitude_1, certitude_2, certitude_3, 101, ...]