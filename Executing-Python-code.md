Sometimes, due to a lack of time or simply because of language complications, you may want to add a Darwin filter that executes Python code.

Some functions were written exactly for that purpose, and are located in `/toolkit/PythonUtils.{hpp, cpp}`. However, there were not fully tested, so please be careful when using them. To make a Python script work, you just need to provide a **virtual environment path**, as well as a **Python module** and the **function name** that you want to run.

Here is an example below:

```cpp
int main(int argc, char **argv) {
    std::string python_path_str = "./testenv/bin/python";
    std::string module_str = "request_test";
    std::string function_str = "make_dummy_request";
    wchar_t *program_name = nullptr;
    PyObject *py_function = nullptr;
    PyObject *py_module = nullptr;
    PyObject *py_result = nullptr;

    if (!darwin::pythonutils::InitPythonProgram(python_path_str, &program_name) ||
        !darwin::pythonutils::ImportPythonModule(module_str, &py_module) ||
        !darwin::pythonutils::GetPythonFunction(py_module, function_str, &py_function) ||
        !darwin::pythonutils::CallPythonFunction(py_function, &py_result)) {
        std::cout << "Exiting" << std::endl;
        std::exit(EXIT_FAILURE);
    }

    PyObject *py_unicode_str = nullptr;

    if ((py_unicode_str = PyUnicode_AsUTF8String(py_result)) == nullptr) {
        std::cout << "An error occured while getting the Unicode object from the function result" << std::endl;
        PyErr_Print();
        std::exit(EXIT_FAILURE);
    }

    char *result_char = nullptr;

    if ((result_char = PyBytes_AsString(py_unicode_str)) == nullptr) {
        std::cout << "An error occurred while getting the C string object from the Unicode object" << std::endl;
        PyErr_Print();
        std::exit(EXIT_FAILURE);
    }

    darwin::pythonutils::ExitPythonProgram(&program_name);

    auto result_str = std::string(result_char);
    std::cout << result_str << std::endl;

    std::exit(EXIT_SUCCESS);
}
```