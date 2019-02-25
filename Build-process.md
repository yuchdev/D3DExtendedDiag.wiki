## Problems and solutions of the project build process

### General information

Build files are being generated with `cmake` command. Boost and Qt path and version could vary on different systems and should be passed as `cmake` command-line options. If you want to pass any compilation option, you should use the standard `cmake` option `-D`

Example:

`cmake .. -DCMAKE_PREFIX_PATH=C:/Qt/5.10/msvc2015 -DOPENSSL_ROOT_DIR=C:\openssl\x32\static`

### Differences between 32- and 64-bit versions
We will start from supporting 64-bit version, however, there are many people still using 32-bit systems. In that case, appropriate path should be dynamically added to PATH environment variable by `CMakeLists` script.

### Path to Boost

In most of the cases Cmake perfectly finds Boost using standard script FindBoost.cmake. However, if your path differs from standard, you should set it explicitly

Just set the path to the whole Boost framework with all libraries and includes

`-DBOOST_ROOTDIR=D:/boost/`

Or if you want to set only the path to libraries

`-DBOOST_LIBRARYDIR=c:/boost/lib32-msvc-14.0`

### Setting Windows Target Platform

**Problem:**
  
During Cmake generation on different systems, Target Platform error may appear. Cmake finishes its work without any errors, however, compilation fails with hundreds of errors looks like `Constant is too big`. 

**Solution:**  

This is connected to define NTDDI_VERSION and could be solved by explicit setting the target platform

* For Windows 7` -DCMAKE_SYSTEM_VERSION=6.1`
* For Windows 8` -DCMAKE_SYSTEM_VERSION=7.1`
* For Windows 10` -DCMAKE_SYSTEM_VERSION=8.1`

Thus, this is how Windows 10 cmake command may look like, with Qt located in `C:/Qt/Qt5.6.0/5.6/msvc2015` directory and Boost in `C:/boost/lib32-msvc-14.0`:

`cmake .. -DBOOST_LIBRARYDIR=c:/boost/lib32-msvc-14.0 -DCMAKE_PREFIX_PATH=c:/Qt/Qt5.6.0/5.6/msvc2015 -DCMAKE_SYSTEM_VERSION=8.1`

https://blogs.msdn.microsoft.com/vcblog/2015/07/29/developing-for-windows-10-with-visual-c-2015  
https://cmake.org/Bug/view.php?id=15670  
https://gitlab.kitware.com/cmake/cmake/commit/3f077996f58ca905125fc2387614b24c68c6f09e  
https://github.com/floooh/fips/issues/84  
http://stackoverflow.com/questions/31857315/how-can-i-use-cmake-to-generate-windows-10-universal-project  

## Build configuration

If you want to compile statically-linked configuration, do not pass any additional params to `cmake` script. If you want it to be based on shared modules, pass `-DSHARED`
