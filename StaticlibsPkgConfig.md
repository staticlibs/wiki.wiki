About pkg-config
----------------

### Links

 - [official site](http://www.freedesktop.org/wiki/Software/pkg-config/)
 - [wikipedia article](https://en.wikipedia.org/wiki/Pkg-config)
 - [man page](http://linux.die.net/man/1/pkg-config)
 - [descriptors guide](http://people.freedesktop.org/~dbn/pkg-config-guide.html)
 - [ready-to-use binaries for Windows](https://github.com/staticlibs/tools_windows_pkgconfig)

### General info

`pkg-config` is a cross-platform utility that allows to query the information about the "installed" libraries. It allows to inspect compiler-include and linker flags for libraries, that are installed into the location that is default for this platform (`/usr/lib*` on Linux), or specified explicitly using `PKG_CONFIG_PATH` library. On Linux `pkg-config` primarily used to query the details about the system shared libraries. 

#### pkg-config descriptors

`pkg-config` reads the information about libraries from the `*.pc` descriptor files. Descriptor example for system `zlib` library:

    prefix=/usr
    exec_prefix=${prefix}
    libdir=${prefix}/lib/x86_64-linux-gnu
    sharedlibdir=${libdir}
    includedir=${prefix}/include

    Name: zlib
    Description: zlib compression library
    Version: 1.2.7

    Requires:
    Libs: -L${libdir} -L${sharedlibdir} -lz
    Cflags: -I${includedir}

To enable `pkg-config` support for our own `my_lib` library we need to generate `libmy_lib.pc` file and install `libmy_lib.so`, `libmy_lib.lib`, headers, and `libmy_lib.pc` to the default location inside `/usr/lib*`.

### Build-local descriptors

That "install" method is problematic for non-Linux platforms that lacks uniform `/usr/lib` location. To solve this we can use "build local" (valid during one single build session) `.pc` descriptors with absolute paths to project headers and libraries inside the build directory. That way we need to point all the dependent projects to the single `<build_dir>/lib/pkgconfig` directory for `.pc` files and add such directory to `PKG_CONFIG_PATH` temporary (only for this build session).

This method is fully cross-platform and requires only the `pkg-config` tool for your platform. Example of such "build-local" `pkg-config` descriptor for [staticlib_httpserver](https://github.com/staticlibs/staticlib_httpserver) library:

    Name: staticlib_httpserver
    Description: Embedded async HTTP 1.1 server based on a source code from https://github.com/splunk/pion
    URL: https://github.com/staticlibs/staticlib_httpserver
    Version: 5.0.7.6

    Requires: log4cplus openssl 
    Requires.private: 
    Libs: -LC:/Users/Administrator/projects/staticlib_httpserver/build/lib -lstaticlib_httpserver
    Libs.private: 
    Cflags: -IC:/Users/Administrator/projects/staticlib_httpserver/include \
            -IC:/Users/Administrator/projects/staticlib_httpserver/asio/asio/include \
            -DASIO_STANDALONE -DASIO_HAS_STD_CHRONO \
            -D_WIN32_WINNT=0x0501 -DWIN32_LEAN_AND_MEAN \
            -DPION_STATIC_LINKING -DPION_USE_LOG4CPLUS -DPION_HAVE_SSL 

Using pkg-config with Staticlibs
--------------------------------

CMake provides a [FindPkgConfig](https://cmake.org/cmake/help/v3.0/module/FindPkgConfig.html) package to
use `pkg-config` from CMake scripts. It provides `pkg_check_modules` command that takes a list of packages to check, calls `pkg-config` and sets a number of variables (with posfixes like `_INCLUDE_DIRS` and `_CFLAGS`) with the result details.

Statilibs provides [staticlib_pkg_check_modules](https://github.com/staticlibs/cmake/blob/master/macros/staticlib_pkg_check_modules.cmake) macro that enhances `pkg_check_modules` with the support for "build-local" `*.pc` descriptors. This macro additionally checks `${CMAKE_LIBRARY_OUTPUT_DIRECTORY}/pkgconfig` for build-local `*.pc` files. Usage example:

    # prepare required libs list
    set ( ${PROJECT_NAME}_DEPS
            staticlib_utils
            staticlib_io
            icu-i18n )
    # call pkg-config
    staticlib_pkg_check_modules ( ${PROJECT_NAME}_DEPS_PC REQUIRED ${PROJECT_NAME}_DEPS )
    # use the results
    target_include_directories ( ${PROJECT_NAME} BEFORE PRIVATE      
        ${${PROJECT_NAME}_DEPS_PC_INCLUDE_DIRS} )

See also
--------

 - [StaticlibsDependencies](https://github.com/staticlibs/wiki/wiki/StaticlibsDependencies) about the dependencies management in Staticlibs that is done using `pkg-config`