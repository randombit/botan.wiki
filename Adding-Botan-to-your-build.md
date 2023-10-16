
CMake
--------

https://raw.githubusercontent.com/randombit/rnp/master/cmake/Modules/FindBotan2.cmake has a cmake script for detecting Botan version and features

Conan
-------

Botan is [available in conan-center](https://bintray.com/conan/conan-center/botan%3A_) and can be integrated as a conan dependency via `botan/x.y.z`. The associated recipe is maintained in [conan-center-index](https://github.com/conan-io/conan-center-index/tree/master/recipes/botan/all).

Visual Studio
--------------

[Build Botan](https://botan.randombit.net/handbook/building.html#on-windows) using the Visual Studio Developer Command Prompt. Make sure to use the command prompt matching your target architecture when building Botan, e.g., when building Botan for amd64 use the `x64 Native Tools Command Prompt`.

To link your application against Botan, update the following of your Visual Studio project's properties:

* *VC++ Directories -> Include Directories*: Add path to Botan headers, e.g., `C:\Botan\include`
* *VC++ Directories -> Library Directories*: Add path to botan-3.lib, e.g., `C:\Botan`
* *Linker -> Input -> Additional Dependencies*: Add `botan-3.lib`

SCons
-------

Write me

Autoconf
----------

Write me
