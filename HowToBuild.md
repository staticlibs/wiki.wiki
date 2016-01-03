How to build Staticlibs projects
================================

CMake
-----

[CMake](http://cmake.org/) is required for all Staticlibs projects. 

Minimal supported CMake version is 2.8.12 due to extensive use of [target_compile_options](https://cmake.org/cmake/help/v2.8.12/cmake.html#command:target_compile_options) command that was added in this version.

Unfortunately RHEL/CentOS 7 Linux distributions contain only 2.8.11 version of CMake, so custom CMake (e.g. built from sources) is required for them. The following snippet can be used to build CMake 2.8.12.2 on RHEL/CentOS 7 and install it to `/usr/local`:

    sudo yum groupinstall -y "Development Tools"
    git clone https://github.com/Kitware/CMake.git
    cd CMake
    git checkout v2.8.12.2
    ./configure 
    make
    sudo make install
    cmake --version
    > cmake version 2.8.12.2

Any newer CMake version should work fine so official latest binary downloads for Windows and Brew/MacPorts version for MacOS can be used.
    
Pkg-Config
----------

[pkg-config](http://www.freedesktop.org/wiki/Software/pkg-config/) utility is required only if selected Staticlibs project has dependencies that are not header-only. Self-contained libraries like [staticlib_httpserver](https://github.com/staticlibs/staticlib_httpserver) or header-only libraries like [staticlib_io](https://github.com/staticlibs/staticlib_io) do *not* require `pkg-config`.

`pkg-config` is used for dependency management. On Linux it allows to choose between bundled and system-provided dependencies ()

#TODO: continue

For Windows users ready-to-use binary version of `pkg-config` can be obtained from [tools_windows_pkgconfig](https://github.com/staticlibs/tools_windows_pkgconfig) repository.
See [PkgConfig](https://github.com/staticlibs/wiki/wiki/PkgConfig) for Staticlibs-specific details about `pkg-config` usage.

This project depends on a [zlib](https://github.com/madler/zlib) and on a number of Staticlib libraries.

See [StaticlibsDependencies](https://github.com/staticlibs/wiki/wiki/StaticlibsDependencies) for more 
details about dependency management with Staticlibs.

To build this project manually:

 * checkout all the dependent projects
 * configure these projects using the same output directory:

Run:

    mkdir build
    cd build
    cmake .. -DCMAKE_LIBRARY_OUTPUT_DIRECTORY=<my_lib_dir>

 * build all the dependent projects
 * configure this projects using the same output directory and build it:

To build the library on Windows using Visual Studio 2013 Express run the following commands using
Visual Studio development command prompt 
(`C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools\Shortcuts\VS2013 x86 Native Tools Command Prompt`):

    git clone https://github.com/staticlibs/staticlib_unzip.git
    cd staticlib_unzip
    mkdir build
    cd build
    cmake .. -DCMAKE_LIBRARY_OUTPUT_DIRECTORY=<my_lib_dir>
    msbuild staticlib_unzip.sln

To build on other platforms using GCC or Clang with GNU Make:

    cmake .. -DCMAKE_CXX_FLAGS="--std=c++11"
    make

See [StaticlibsToolchains](https://github.com/staticlibs/wiki/wiki/StaticlibsToolchains) for 
more information about the toolchain setup and cross-compilation.
