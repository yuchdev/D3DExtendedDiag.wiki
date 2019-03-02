Coding convention is flexible, but within one subproject the code should follow unified convention.

* We won't be inventing anything new, for general C++ code the most suitable convention is [Google Coding Standard](https://google.github.io/styleguide/cppguide.html)

* Exceptions from Google Standard:
    * we allow C++ exceptions
    * we prefer `#pragma once` instead of `#define` guard, as it is supported by most of the modern compilers
    * we use `using namespace mynamespace;` in the paired *.cpp file, i.e. if `myclass.h` contains `namespace mynamespace { }`, myclass.cpp allows `using namespace mynamespace;`

* For GUI components implemented using Qt framework code standard is [Qt Coding Style](https://wiki.qt.io/Qt_Coding_Style)

* For Windows API related code modified Hungarian notation is used. Including variable type in the variable name probably is not necessary for modern IDE/Code editors

* Differences between coding standards should be considered even during design decisions, for example, Qt does not promote constant methods due to a widely used signal-slot pattern, but in Google Coding Standard method is constant by default, non-constant by request

Structure of a typical C++ project is the following:

* `library_name/src/*.cpp`
* `library_name/include/library_name.*/h`
* `library_name/test`

It is done to add library name in the `#include` directive so that to see where from header comes

Meanwile, C++/Qt library (not executable!) is an exception. It has a different, flat structure:

* `library_name/library_name/*.cpp`
* `library_name/library_name/*.h`
* `library_name/test`

This is done because more complicated layout creates a complication for moc-files autogenerating.

For the build system, CMake is used. It should be treated as a production code and is maintained as a part of the codebase

We can use this tutorial as a starting point: [Modern Cmake](https://cliutils.gitlab.io/modern-cmake/)
