
CMake
--------

### Use an installed Botan

Starting with version 3.3.0 Botan includes `botan-config.cmake` module to discover the installed library binaries and headers.
More information is available in the [*Building The Library*](https://botan.randombit.net/handbook/building.html#cmake) chapter of the handbook.

For older Botan versions you could use one of the following find modules:

- https://raw.githubusercontent.com/randombit/rnp/master/cmake/Modules/FindBotan2.cmake has a cmake script for detecting Botan version and features
- https://github.com/keepassxreboot/keepassxc/blob/develop/cmake/FindBotan.cmake

### Use CMake to download and build Botan

There is no official support for downloading and building Botan with CMake.

You could use one of the following CMake scripts instead:

- https://github.com/Tectu/botan-cmake
- https://gitlab.com/44100Hz/cmake-for-botan

Conan
-------

Botan is [available in conan-center](https://conan.io/center/recipes/botan) and can be integrated as a Conan dependency via `botan/x.y.z`. The associated recipe is maintained in [conan-center-index](https://github.com/conan-io/conan-center-index/tree/master/recipes/botan/all).

Visual Studio
--------------

[Build Botan](https://botan.randombit.net/handbook/building.html#on-windows) using the Visual Studio Developer Command Prompt. Make sure to use the command prompt matching your target architecture when building Botan, e.g., when building Botan for amd64 use the `x64 Native Tools Command Prompt`.

To link your application against Botan, update the following of your Visual Studio project's properties:

* *VC++ Directories -> Include Directories*: Add path to Botan headers, e.g., `C:\Botan\include`
* *VC++ Directories -> Library Directories*: Add path to botan-3.lib, e.g., `C:\Botan`
* *Linker -> Input -> Additional Dependencies*: Add `botan-3.lib`

Be careful when mixing debug and release builds as this might result in hard to diagnose issues on Windows.