Goals
-----

Staticlibs libraries implement dependency management to achieve the following goals:

 - first-class support for both system shared dependencies and static dependencies (built from sources during this build session)
 - separate handling for "public" (client requires headers) and "private" (client does not require headers, but requires library if it is static) transitive dependencies
 - ability to specify required dependency version
 - same level (as on Linux) of support on Windows and on Mac
 - for cross-compilation - support for a libraries from sysroot 

Local pkg-config descriptors
----------------------------

While most of the points above can be achieved using plain CMake - by collecting and exporting "private" and "public" set of flags/libs from dependencies as global CMake variables - it makes quite hard to inspect the dependencies of the given project.

Instead Staticlibs uses `pkg-config` through [staticlib_pkg_check_modules](https://github.com/staticlibs/cmake/blob/master/macros/staticlib_pkg_check_modules.cmake) wrapper for all the dependency management. And dependency details for any selected project can be inspected (after the initial `cmake ..` run) in generated `*.pc` descriptors in `${CMAKE_LIBRARY_OUTPUT_DIRECTORY}/pkgconfig` directory.

See also
--------
 - [StaticlibsPkgConfig](https://github.com/staticlibs/wiki/wiki/StaticlibsPkgConfig#using-pkg-config-with-staticlibs) section for more details about `pkg-config` utility.