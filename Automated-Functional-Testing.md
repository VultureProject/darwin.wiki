## Description

Darwin developers uses a simple python tester for functional testing.

_Note: Only tested on FreeBSD 12/HBSD 12.1_

## Dependencies

* Python 3.6.9 or above
  * [Darwin client python](https://github.com/VultureProject/darwin-client-python)
  * redis 3.3.8 or above
* Darwin dependencies
* Redis 4.0.14 or above
* Valgrind _(if you plan to use it)_

## Running test


```bash
cd tests/
python3 test.py
```

If some errors occurs, you can find the logs in `test_error.log`.

## Configuring test

You can configure the testing paths in `tests/conf.py`

Options:
* **TEST_FILES_DIR** _(string)_: Root path for all files created during tests. This includes configuration files, sockets, pid files and some logging files (darwin_manager.log but not darwin.log)
* **DEFAULT_MANAGER_PATH** _(string)_: Path to the manager.py
* **DEFAULT_FILTER_PATH** _(string)_: Path to the darwin filter directory
* **DEFAULT_PYTHON_EXEC** _(string)_: Path to the python executable used to launch the manager
* **VALGRIND_MEMCHECK** _(bool)_: Enable or disable valgrind tests on filters _(Note: disable on BSD systems)_
* **DEFAULT_PROTOCOL** _(string)_: Sets the default protocol to use for spawning and communicating with the filters ('tcp', 'udp' or 'unix', note that most tests won't work with udp)
* **DEFAULT_ADDRESS** _(string)_: default address to use if the default protocol is udp or tcp

Example:
```python
TEST_FILES_DIR = '/tmp'
DEFAULT_MANAGER_PATH = '/home/darwin/manager/manager.py'
DEFAULT_FILTER_PATH = '/home/darwin/filters/'
DEFAULT_PYTHON_EXEC = 'python3'
DEFAULT_PROTOCOL = 'tcp'
DEFAULT_ADDRESS = '127.0.0.1:12121'
VALGRIND_MEMCHECK = False
```

Note: Network can also be set by passing arguments to the test.py script :

```bash
python test.py [--tcp | --udp | --unix] [ip_address]
```

## Developing test

### Tools

The tools are generic methods used across tests.
They are available in `tests/tools/`.

Available tools:
* **output**: methods used to print a test result
* **darwin_utils**: methods used to configure, start and stop darwin
* **filter**: Filter object used to manage filter execution and configuration
* **redis_utils**: class used to generate temporary Redis server instances (please use it for filter tests requiring Redis, see flogs tests for an example of usage)

### Modules

Each test "family" **MUST** be in its own directory _(Ex. `manager_socket`)_.

The directory **MUST** contain:
* \_\_init__.py
* test.py

The file `test.py` **MUST** contain a method called `run()` that runs all the tests in the directory.
We recommend to organize your tests in different files and to call them in the `test.py` of your directory.

Example:

**tests/example/example.py**
```python
from tools.darwin_utils import darwin_configure, darwin_remove_configuration, darwin_start, darwin_stop
from tools.output import print_result


def run():
    tests = [
        example_test,
    ]

    for i in tests:
        print_result("Example: " + i.__name__, i())

def example_test():
    ret = True

    darwin_configure('{}')
    process = darwin_start()

    # Do something here

    darwin_stop(process)
    darwin_remove_configuration()
    return ret
```

**tests/example/test.py**
```python
import example.example as example

def run():
    print('Example Results:')

    example.run()

    print()
    print()
```

### The main

There is a `test.py` at the root of the  `tests` directory.
It runs the `test.py` of the directories.

You need to add your tests in it for them to be executed.

Example:

**tests/test.py**
```python
import logging
from sys import stderr
import example.test as example


if __name__ == "__main__":
    logging.basicConfig(filename="test_error.log", filemode='w', level=logging.ERROR)

    example.run()

    print("Note: you can read test_error.log for more details", file=stderr)
```