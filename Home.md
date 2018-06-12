Welcome to the AWS C++ SDK wiki!

## General FAQ
### How do I build the SDK from source?
See the detailed [step-by-step guide](https://github.com/aws/aws-sdk-cpp/wiki/Building-the-SDK-from-source-on-EC2) to get started.
### How do I turn on logging?
The type of logger and the verbosity are specified during the SDK initialization in the `SDKOptions` argument.  
Specifying any verbosity level other than `LogLevel::Off` will turn on the default logger.  
The default logger will write to the filesystem; the file is named using the following convention `aws_sdk_YYYY-MM-DD-HH.log`. The logger creates a new file on the hour.
There are six levels of verbosity:
1. Off (the default)
1. Fatal
1. Error
1. Warn
1. Info
1. Debug
1. Trace

For example, to turn on Debug logs:
```cpp
Aws::SDKOptions options;
options.loggingOptions.logLevel = Aws::Utils::Logging::LogLevel::Debug;
Aws::InitAPI(options);
// ...
Aws::ShutdownAPI(options);
```
The SDK also ships with a console logger that will print messages to the standard output. To use the console logger instead of the default filesystem logger:
```cpp
#include <aws/core/utils/logging/ConsoleLogSystem.h>

using namespace Aws::Utils::Logging;
Aws::SDKOptions options;
options.loggingOptions.logLevel = LogLevel::Debug;
options.loggingOptions.logger_create_fn = [] { return std::make_shared<ConsoleLogSystem>(LogLevel::Trace); };
Aws::InitAPI(options);
// ...
Aws::ShutdownAPI(options);
```
### What compilers do you support?
Currently we support the following compilers:
1. GCC 4.9.x and later
1. Clang 3.3 and later
1. MSVC 12.0 and later i.e. Visual Studio 2013 and later
### I'm stuck with an old compiler (pre-C++11), how can I use the SDK?
_Coming soon_
### What versioning scheme do you follow?
_Coming soon_
### What is the deal with `InitAPI` and `ShutdownAPI`?
_Coming soon_
### Why do you have `Aws::String`? How is it different from `std::string`?
_Coming soon_
### CMake build options
_Coming soon_
