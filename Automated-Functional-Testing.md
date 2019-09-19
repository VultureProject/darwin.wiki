## Description

Darwin developers uses a simple python tester for functional testing.

_Note: Only tested on FreeBSD 12_

## Dependencies

* Python 3.6.9 or above

## Running test

```bash
cd tests/
python3 test.py
```

If some errors occurs, you can find the logs in `test_error.log`.

## Configuring test

You can configure the testing paths in `tests/conf.py`

Options:
* **MANAGEMENT_SOCKET_PATH** _(string)_: Path to the manager's UNIX socket
* **DEFAULT_CONFIGURATION_PATH** _(string)_: Path to the temporary darwin configuration _(should be removed automatically after the test end)_
* **DEFAULT_MANAGER_PATH** _(string)_: Path to the manager.py
* **DEFAULT_FILTER_PATH** _(string)_: Path to the darwin filter directory

Example:
```python
MANAGEMENT_SOCKET_PATH = '/var/sockets/darwin/darwin.sock'
DEFAULT_CONFIGURATION_PATH = '/tmp/darwin.conf'
DEFAULT_MANAGER_PATH = '/home/darwin/manager/manager.py'
DEFAULT_FILTER_PATH = '/home/darwin/filters/'
```

## Developing test

### Tools

The tools are generic methods used across tests.
They are available in `tests/tools/`.

Available tools:
* **output**: methods used to print a test result
* **darwin_utils**: methods used to configure, start and stop darwin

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