## Development tools

1. The installation tools
2. [YouCompleteMe](https://github.com/Valloric/YouCompleteMe/) vim plugin. The `CMakeLists.txt` file has an option to `set(CMAKE_EXPORT_COMPILE_COMMANDS ON)`, which automatically exports the information needed by YouCompleteMe to compile the program as it is edited.
3. [Doxygen](http://www.stack.nl/~dimitri/doxygen/) is used to generate documentation for the code. This is done *automatically* via Travis CI, however if you wish to do it manually, you will need Doxygen.
4. [github-changelog-generator](https://github.com/skywinder/github-changelog-generator) is used to generate the change log.
5. [ClangFormat](https://clang.llvm.org/docs/ClangFormat.html) version `7.0.0` is used to format the code.
6. [Travis CI](https://travis-ci.org/) is used for continuous integration and documentation building.

## Need to know

1. DynamoRIO (as of April 2018) does not play well with libraries that violate its thread local storage (TLS) assumptions, in their clients. Specifically, if `pthread` libraries are included in the DynamoRIO *client*, the program will not function. The *target* application of the DynamoRIO client *may* use `pthread` libraries or any others, they do not affect DynamoRIO
	+ Boost filesystem similarly does not play well with DynamoRIO.
1. Before pushing any code, please run the `run-before-push.sh` script. This will automatically update the changelog and format all `C++` code.
1. Before creating an issue or a pull request, please refer to their respective templates.

## General

1. Documentation for this code is hosted [here](https://www.zwimer.com/DrShadowStack/docs/html/index.html), and the source of the documentation is the `docs` directory.
1. The `CMakeLists.txt` has a variable `DEFAULT_MODE` used to specify whether the default mode of the shadow stack is internal or external.
1. The `CMakeLists.txt` has a variable `DEBUG_MODE`. If this variable is defined, the program will log important actions. The output of this all will be stored in the log file specified by `DR_SS_LOG_FILE`. The default log file name is "dr_shadow_stack.log". Note: the log file will *only* be created if `DEBUG_MODE` is defined.
1. The `CMakeLists.txt` has a variable `DEBUG_MODE`. If this variable is defined as `VERBOSE`, the program will log many actions. The output of this all will be stored in the log file specified by `DR_SS_LOG_FILE`. The default log file name is "dr_shadow_stack.log". Note: the log file will *only* be created if `DEBUG_MODE` is defined.
1. If a file includes both `dr_api.h` and a DynamoRIO extension such as `drmgr.h`, the `dr_api.h` include statement *must* be come before the other- if they are placed in the incorrect order, compilation errors may occur.
1. DynamoRIO examples are located [here](http://dynamorio.org/docs/API_samples.html) 
1. If the DynamoRIO client uses and extensions, they must be noted in the `CMakeLists.txt` file. For example:
```cmake
use_DynamoRIO_extension(${SS_DR_CLIENT_SO} "drmgr")
```