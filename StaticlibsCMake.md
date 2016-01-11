CMake usage in Staticlibs
=========================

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

See [StaticlibsToolchains](https://github.com/staticlibs/wiki/wiki/StaticlibsToolchains) for information about CMake toolchains configuration.
