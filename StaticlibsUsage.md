How to use Staticlibs libraries
-------------------------------

This page describes how to build and use Staticlibs libraries in "standalone" binary form with existing projects.
In this scenario top-level project can use any build system (doesn't require to use CMake and any Staticlib-specific bits).

As an alternative, to include Staticlibs libraries as CMake subprojects and use them in "integrated" mode see [StaticlibsPlatform](https://github.com/staticlibs/wiki/wiki/StaticlibsPlatform).

Sections:

 - [Prerequisites](#prerequisites)
 - [External libraries](#external-libraries)
 - [Staticlibs libraries](#staticlibs-libraries)

Prerequisites
-------------

 - [CMake](http://cmake.org/), see [StaticlibsCMake](https://github.com/staticlibs/wiki/wiki/StaticlibsCMake)
 - `pkg-config`, see [StaticlibsPkgConfig](https://github.com/staticlibs/wiki/wiki/StaticlibsPkgConfig)

External libraries
------------------

Staticlibs libraries
--------------------

TODO

Header-only standalone libraries like [staticlib_io](https://github.com/staticlibs/staticlib_io) and [staticlib_ranges](https://github.com/staticlibs/staticlib_ranges) have no requirements on their usage. There are no configure-time headers manipulations in header-only Staticlib projects, so header files can be included directly into the main projects or can be installed manually to `/usr/local`.

Staticlib headers usually lives under the `staticlibs/[project_name]` include path and also contain the "exported" headers file: `staticlibs/[project_name].hpp`.

Like all other libs, header-only projects can generate [build-local pkg-config descriptors](https://github.com/staticlibs/wiki/wiki/StaticlibsPkgConfig#build-local-descriptors), but they are completely optional.

Libs with no dependencies
-------------------------

Standalone libraries like [staticlib_httpserver](https://github.com/staticlibs/staticlib_httpserver) (that actually depends on [ASIO](https://think-async.com/Asio/AsioStandalone) but already includes it as a submodule) can be built like usual CMake projects:

    git clone --recursive https://github.com/staticlibs/staticlib_httpserver.git
    cd staticlib_httpserver
    mkdir build
    cd build
    cmake ..
    cmake --build .

On Windows these commands should be run in terminal Visual Studio development command prompt, 
(e.g. `C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools\Shortcuts\VS2013 x86 Native Tools Command Prompt` for VS2013).

On Linux and Mac `-DCMAKE_CXX_FLAGS="--std=c++11"` flag may be required for the `cmake ..` invocation.

Libs with dependencies
----------------------

To include libraries like [staticlib_serialization](https://github.com/staticlibs/staticlib_serialization) and
[staticlib_icu](https://github.com/staticlibs/staticlib_icu) into your project, `pkg-config` utility is required to be in `PATH` (see [StaticlibsPkgConfig](https://github.com/staticlibs/wiki/wiki/StaticlibsPkgConfig) for more details).

All dependent libraries must also be included into the top-level project build as CMake "subdirectories" or be installed into the location accessible to `pkg-config`. Given that, Staticlib projects can be included into top-level project as CMake "subdirectory" and used the same way as other libraries managed with `pkg-config`.

See [StaticlibsDependencies](https://github.com/staticlibs/wiki/wiki/StaticlibsDependencies) for more details on dependencies handling.

Builds with different toolchains
--------------------------------

Building in the way described above, libraries will be built using the default set of compilers flags for the current platform. It may be the expected situation, e.g. when these flags are set in top-level project.

Staticlibs also allows to control the exact set of compiler flags and other build environment details (e.g. for cross-compilation). 
Predefined toolchain files are contained in [cmake helper repo](https://github.com/staticlibs/cmake),
that also contains some useful macros. See [StaticlibsToolchains](https://github.com/staticlibs/wiki/wiki/StaticlibsToolchains) for details on toolchains usage.
