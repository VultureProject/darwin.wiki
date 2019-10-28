# Description
Darwin now has a centralized Redis manager, that allows to handle concurrent Redis connections for each thread of a filter.

This page is here to help developers use Redis.

# How it works
Each Filter has a manager, handling globally Redis connections for the threads, so each thread owns an active and separate connection to Redis to add/fetch data to.

A *janitor thread* handles those connections to keep used ones open (PING every 5 senconds), and closes inactive ones dynamically (if not used for more than 20 seconds).
All a thread has to do is to get the RedisManager instance (global instance handling all the connections), then do a simple query, the manager will automatically get the thread's connection and use it to query Redis.

Of course, if the connection was previously closed for inactivity, it will first be reopened before querying.

The manager allows to define the connection to Redis either with an IP:port or with a path to a unix socket.
It will also try to resolve master/slave relations and will connect to master automatically if necessary.
If the master becomes unavailable, the manager will then request the slave. Be careful though, as it will always query the master even for write queries, and will simply forward the answer, be it a success (and/or associated data) or a failure (in case of writing attempt).

**This is the filter's responsibility to handle return codes and ascertain the call was successful !**

The querying function was built for flexibility, and will always return the query status (be it an error, an integer, a string, an array...).
Different prototypes allows the user to recover the data type expected (an integer, a string or an array).
In the case of an array, boost::any type is used to store data, and it is the filter's responsibility to parse correctly the object. Note that the structure shape will not differ from the one returned by Redis.

# Usage
For a filter, only two steps are necessary:
- the setup (before launching the threads):
```
darwin::toolkit::RedisManager& redis = darwin::toolkit::RedisManager::GetInstance();
return redis.SetUnixPath(redis_socket_path);
```

- a query without data return:
```
darwin::toolkit::RedisManager& redis = darwin::toolkit::RedisManager::GetInstance();
result = redis.Query(std::vector<std::string>{"LPUSH", _redis_list_name, logs});
```
*example taken from Flogs*

Data returned must be passed as a reference in parameters, thus this specific query won't return any data except the return code.

- a query with an array data return:
```
std::any result;
darwin::toolkit::RedisManager& redis = darwin::toolkit::RedisManager::GetInstance();
if(redis.Query(std::vector<std::string>{"SPOP", _redis_list_name, std::to_string(len)}, result) != REDIS_REPLY_ARRAY)
{
    DARWIN_LOG_ERROR("AnomalyThread::REDISPopLogs:: Not the expected Redis response");
    return -1;
}

try {
    result_vector = std::any_cast<std::vector<std::any>>(result);
}
catch (const std::bad_any_cast&) {}

DARWIN_LOG_DEBUG("Got " + std::to_string(result_vector.size()) + " entries from Redis");

for(auto& object : result_vector) {
    try {
        logs.emplace_back(std::any_cast<std::string>(object));
    }
    catch(const std::bad_any_cast&) {}
}
```
*example taken from Ftanomaly*

The data returned is passed by reference in the **result** variable as a boost::any, that can be casted (with try/catch) with the expected data types.

Of course, the result code should be checked before.


This return code can be any of:
- REDIS_REPLY_STATUS
- REDIS_REPLY_ERROR
- REDIS_REPLY_INTEGER
- REDIS_REPLY_NIL
- REDIS_REPLY_STRING
- REDIS_REPLY_ARRAY

