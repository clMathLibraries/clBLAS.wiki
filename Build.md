## Using CMake build infrastructure

### Operating Systems

clBLAS is supported for Linux and Windows. MacOS is not officially supported.

### CMake Overview

clBLAS does not provide Microsoft Visual Studio project files, makefiles, or any other native build infrastructure for its examples. Instead, it includes a file named CMakeLists.txt in the root directory, and  uses CMake as a 'master' build system to GENERATE native build files, such as Visual Studio projects, nmake makefiles, UNIX makefiles, or Mac xcode projects. 
* **NOTE**: CMake is very similar to the autoconf tool 'configure', except it is cross-platform and it integrates many features in addition to building. With CMake the native OS build files are GENERATED, so changes made to the native build files are overwritten the next time CMake runs.

[CMake](http://www.cmake.org/) is freely available for download on the web; the minimum required version is 2.8.

## Offline Kernel Compilation
Historically, clBLAS has not supported offline kernel compilation: the OpenCL kernels were generated at runtime based on parameters passed into the library. This work flow has provided clBLAS with great flexibility across different platforms, drivers and hardware. However, the overhead of online compilation calling clBuildProgram() has become a bottleneck for many use cases of the library. 

In this regard, offline compilation is added as a new feature to clBLAS. Currently, only a subset of GEMM and TRSM in three trageted devices (Hawaii, Tahiti and Bonaire) supports offline compilation. Offline compilation has been tested on both Windows and Linux systems.

By default, offline compilation is disabled. The offline compilation can be enabled from CMake.
![cmake offline layout](Build.img/cmake.offline.png)

1. To compile the static kernels shipped with the library  for the Hawaii device, select "OCL_OFFLINE_BUILD_HAWAII_KERNEL" during the library compilation. Similarly, to compile the static kernels  for Tahiti and Bonaire, select "OCL_OFFLINE_BUILD_TAHITI_KERNEL" and "OCL_OFFLINE_BUILD_BONAIRE_KERNEL" .
2. The users are allowed to choose more than one devices for offline compilation. Note this might result in "running out of heap memory" with certain driver. Offline compiling the kernels for 1 target device at a time is recommended.
3. User may supply path to OpenCL compiler by "OCL_COMPILER_DIR". If "OCL_COMPILER_DIR" is not specified, the default compiler in the system will be used.

## clBLAS's build dependencies

The clBLAS library itself contains only one build dependency, but the included test and benchmark programs require several others.  CMake makes it easy to manage dependencies, but they need to be compiled beforehand and proper environment variables declared to point to them.  The build dependencies include
* [AMD APP SDK](http://developer.amd.com/tools-and-sdks/heterogeneous-computing/amd-accelerated-parallel-processing-app-sdk/)
* [Boost]( http://www.boost.org/ )
* [GoogleTest]( https://code.google.com/p/googletest/ )
* [ACML]( http://developer.amd.com/tools-and-sdks/cpu-development/amd-core-math-library-acml/ )

### OpenCL setup
Installing the AMD APP SDK will install all the header and binary files in appropriate locations and will even define the AMDAPPSDKROOT environment variable for you.  This should be all that is needed for CMake to find it's OpenCL dependencies.  This is true across Windows/Linux. AMD APP SDK version 3.0 is recommended (2.9.1 also works).

### Boost setup
Boost is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the bootstrap script is run to compile the build engine, and then the program_options module should be compiled.  The following steps provide an example of compiling boost and setting up an appropriate environment variable for CMake to subsequently be able to find Boost during its configure step. Boost version 1.54 or later recommended.

1. pushd c:\code\boost_1_54_0
2. bootstrap.bat
3. b2 -j 4 --with-program_options address-model=64 toolset=msvc-10.0 link=static stage
4. setx BOOST_ROOT c:\code\boost_1_54_0

Linxu directions are the same, except bootstrap is a shell script and the environment variable would be set similar to

1.  export BOOST_ROOT=/usr/local/src/boost_1_54_0

### Googletest setup
Googletest is provided in source form, and needs to be compiled by the user.  After extracting into the desired location, the user has the option of compiling with the provided native build files (which for windows are very old), but googletest also comes with it's own set of cmakefiles.  It's recommended to use the cmakefile to generate the googletest binaries, especially for the modern visual studio versions.  These directions are the same across Windows and Linux.  When configuring gtest, it is also recommended to change `gtest_force_shared_crt` to ON, to reduce problems associated with multiple CRT's linked into a single application.  Unfortunately, the gtest cmake files do not define an 'INSTALL' target, so it is necessary to build the gtest binaries first and then copy them in a convenient format for googletest to find, such as in the picture below.  It is also convenient to go ahead and build both 64 and 32 bit libraries, with release/debug builds such that 4 flavors of gtest are available for cmake to discover.  A directory layout like below works well.

![googletest layout](Build.img/gtest.layout.png)

### ACML setup
The testing tools from clBLAS will use ACML as a gold version to compare against.  It is recommended to download the ifort compiled version of ACML, run its installer and pick a suitable location to extract it too.  Once installed, create an environment variable named ACML_ROOT (note the picture incorrectly says ACMLROOT) that points to the the flavor of ACML that you would like to use, such as c:\code\acml5.3.1\ifort64 or /opt/acml5.3.1/ifort64 on linux.  CMake will then find all of the appropriate ACML dependencies and compile clBLAS.  On Linux, it helps to set the `LD_LIBRARY_PATH` environment variable to /opt/acml5.3.1/ifort64/lib to locate the ACML .so files at runtime.

After all the dependencies have been installed and built, the environment variables should contain at least the minimum set of all the environment variables circled in red below.  CMake works exactly the same way for linux.

![Environment variable setup screen](Build.img/clBlas.env.var.png)

## CMake clBLAS Configuration

With all of the pre-requisite dependencies downloaded, compiled and setup, cmake is the tool to automate the creation of build environments in a cross-platform manner, generating native build files for a respective platform. When launched, it inspects the host computer and searches for all tools, SDKs, libraries, and code necessary to build the project.

CMake ships with several interfaces to help a developer generate native build files. For X/Windows based systems, CMake has a GUI interface called CMake-gui that incorporates the traditional point-and-click conventions of buttons, list boxes, and search boxes (On linux, cmake-gui is typically installed in a seperate package from cmake; search for cmake-gui using the package managers search mechanism). For CLI-based functionality (including CMD from Windows), CMake has a native command-line executable (the GUI is just a wrapper around the command line). The command line executable is useful for scripting purposes, such as might be used with automated and continuous build systems.

The clBLAS source directory contains the initial CMake files necesasary for configuring clBLAS. In the CMake Window, enter the source code and binary URIs as given in the image below and press Configure. You can also use the 'Browse Source ...' and "Browse Build..." buttons to navigate to the source root and binary folder. It is recommended to create subdirectories for both the branch being built and the compiler being used.

![clBLAS initialbuild](Build.img/cmake.config.initial.png)

As you can see from the filesystem layout, the binary files are built outside of the source code tree.  The /bin directory is a sister directory to the clBLAS source directory, _not a subdirectory_.

![Filesystem build](Build.img/explorer.tree.clblas.png)

Then, click on the Configure button. This will ask you for your choice of generator. In this example, 'Visual Studio 10 Win64' generator is selected, which generates a build tree for 64bit AMD64 executables.

![CMake generators](Build.img/cmake.config.compiler.png)

The selected bin directory is descriptive of the generator used, and is convenient to have generated outside of the source tree because it's easy to start a fresh build (just delete the binaries directory). After selecting the generator, CMake examines the system, finding all the project dependencies and properties, which appear red in the properties box.

While CMake finishes configuring the projects, it prints messages in the output log visible in the bottom textbox within the GUI; this states that CMake found the OpenCL and clBLAS libraries. If not, CMake prints in red text which libraries or header files are missing. This usually means the environment variables that CMake uses to find dependencies are not set up properly.  After the configure button confirms that it can find all dependencies without error, clicking on the `generate` button will generate the actual build files into the binaries directory specified.

![CMake generators](Build.img/cmake.config.dependencies.png)

### Startup projects

After a successful configuration pass, the directory specified initially in the 'Where to build the binaries:' textbox contains an 'clBLAS.sln' file, which can be opened in the appropriate version of Visual Studio. At this point, selecting the 'Build Solution' menu item builds all the generated projects. By default, Visual Studio will have the 'ALL_BUILD' project selected as the 'Startup' project. If a particular project must be run under a debugger (such as a test program), mark it 'Startup' by first right-clicking on the project, then selecting 'Set as Startup Project'.  Then it's possible to hit the debug arrow in visual studio or hit the F10 key to single step into the test and the test framework will be under the control of the debugger.

### Supported compilers

clBLAS currently compiles with Visual Studio 2012, 2013 on Windows.  For Linux, clBLAS can be compilable with at least 4.6 and 4.8 (others may also work, but we haven't tested them and cannot guarantee).
