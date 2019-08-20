# Filter configuration

Darwin is 100% customizable and can be used in different ways, thanks to its configuration file. Several modes are available for each filter:

**1. The filter can reply directly back to its caller**

[[images/darwin_1.png]]

**2. The filter can send its result to the next configured filter**

[[images/darwin_2.png]]

**3. The filter can do both the steps 1 and 2**

[[images/darwin_3.png]]

**4. The filter can send no reply at all**

[[images/darwin_4.png]]

Here is an example of a possible Darwin workflow, combining  different modes for each of its filters:

[[images/darwin_general.png]]

# Connectors

**HAProxy**

Darwin can improve the HAProxy workflow with WAF features. To do so, SPOE (Stream Processing Offload Engine) are used with SPOA (Stream Processing Offload Agent), which is implemented in the Vulture HAProxy project.

[[images/haproxy.png]]

**Rsyslog**

Darwin can also be used with Rsyslog, with the [mmdarwin module](https://github.com/rsyslog/rsyslog/tree/master/contrib/mmdarwin) working on JSON-formatted log lines.

[[images/rsyslog.png]]

**Python code**

Darwin can be used from any piece of Python code, thanks to the [Darwin Python Client](https://github.com/VultureProject/darwin-client-python) project.

[[images/darwin-python.png]]