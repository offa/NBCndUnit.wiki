Frameworks listed on this page do not run in *verbose mode* per default and must therefore enable it.

**Note:** There are boilerplates (named `AllTests.cpp`) in the `examples` directory which have verbose mode already enabled.


# CppUTest

Enabled by `-v` switch; an optional `-c` enables the *optional* colored output.

```cpp

#include <CppUTest/CommandLineTestRunner.h>
#include <vector>

int main(int argc, char** argv)
{
    std::vector<const char*> args(argv, argv + argc);
    args.push_back("-v"); // Enable verbose output
    args.push_back("-c"); // Enable colored output (optional)
    
    return CommandLineTestRunner::RunAllTests(args.size(), &args[0]);
}

```

# libunittest C++

Enabled by `-v` switch.

```cpp

#include <libunittest/main.hpp>
#include <vector>

int main(int argc, char** argv)
{
    std::vector<const char*> args(argv, argv + argc);
    args.push_back("-v"); // Enable verbose output
    
    return unittest::process(args.size(), const_cast<char**>(&args[0]));
}

```