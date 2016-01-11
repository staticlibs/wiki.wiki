CMake Toolchains
----------------

CMake allows to control toolchain details using [CMAKE_TOOLCHAIN_FILE](https://cmake.org/cmake/help/v3.0/variable/CMAKE_TOOLCHAIN_FILE.html) variable. This variable must point to the "toolchain file" that should specify toolchain-related CMake variables. `CMAKE_TOOLCHAIN_FILE` must be set before the project declaration command.

`CMAKE_TOOLCHAIN_FILE` allows to specify variables like `CMAKE_CXX_COMPILER`, `CMAKE_EXE_LINKER_FLAGS` and `CMAKE_LD`.

`CMAKE_TOOLCHAIN_FILE` is required for cross-compilation, but also can be used to specify the native toolchain details, e.g. if both GCC and Clang are installed side by side.

Existing `CMAKE_TOOLCHAIN_FILEs` for cross-compilation may be quite complex, see [android one](https://github.com/taka-no-me/android-cmake/blob/master/android.toolchain.cmake).

Toolchains provided by Staticlibs
---------------------------------

Staticlibs provides [its own set of toolchain files](https://github.com/staticlibs/cmake/tree/master/toolchains). Projects can use the following CMake snippet to enable toolchain support:

    cmake_minimum_required ( VERSION 2.8.12 )
    # toolchain setup
    set ( STATICLIB_TOOLCHAIN linux_amd64_gcc CACHE STRING "toolchain triplet" )
    if ( NOT DEFINED STATICLIB_CMAKE )
        set ( STATICLIB_CMAKE ${CMAKE_CURRENT_LIST_DIR}/cmake CACHE INTERNAL "" )
        set ( CMAKE_TOOLCHAIN_FILE ${STATICLIB_CMAKE}/toolchains/${STATICLIB_TOOLCHAIN}.cmake CACHE INTERNAL "" )
    endif ( )
    # project
    project ( my_project CXX )
    ...

Where `${CMAKE_CURRENT_LIST_DIR}/cmake` must point to the [Staticlibs cmake](https://github.com/staticlibs/cmake) repository.

This way [linux_amd64_gcc](https://github.com/staticlibs/cmake/blob/master/toolchains/linux_amd64_gcc.cmake) toolchain will be used with default `cmake ..` CMake invocation. And any other toolchain can be specified with the following syntax:

    cmake .. -DSTATICLIB_TOOLCHAIN=windows_amd64_msvc

Selected toolchain will also be used for all the subprojects of `my_project`.