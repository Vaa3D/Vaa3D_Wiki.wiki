Following is the instruction to build 64-bit Vaa3D and its plugins on Windows using Visual Studio 2013 with qmake. **Note that Qt4.8.6 is the earliest version fully compatible with VS2013**, hence this article is based upon this requirement.

## Prerequisites
* Microsoft Visual Studio 2013 - Free community version can be downloaded [here.](https://www.visualstudio.com/en-us/news/releasenotes/vs2013-community-vs)
* [Qt4.8.6 source](https://download.qt.io/archive/qt/4.8/4.8.6/) - After download, rename the folder that is unzipped from the package to '4.8.6'.
* [Git](https://git-scm.com/) - This is the bash you need to communicate with Vaa3D repository. 
* [CMake](https://cmake.org/download/) - A cross platform makefile program that allows you to generate project files for your compiler. Most program source contains CMake script (CMakeList.txt) in their packages nowadays. If the source does not provide build executable, like boost's bjam, one will need to use CMake to enable the process.

## Acquire Vaa3D Source
Open Git Bash and navigate to the folder where you wish to build Vaa3D. Then use the following 2 lines to download Vaa3D source and its submodule:

    git clone --recursive https://github.com/Vaa3D/v3d_external.git
    git clone https://github.com/Vaa3D/vaa3d_tools.git

### Create Links Between Vaa3D Main Body and Plugins
The majority of the plug-ins are contained in vaa3d_tools folder. They are separated from the main body of Vaa3D and so it is necessary for qmake to link them first so the building process can proceed. To do this, one needs to create directory links with the following lines in VS2013 x64 Native Tools Command Prompt:

    cd <your Vaa3D path>\vaa3d_tools
    mklink /j  v3d_main ..\v3d_external\v3d_main
    mklink /j  bin ..\v3d_external\bin
    cd ..\v3d_external
    mklink /j  released_plugins_more  ..\vaa3d_tools\released_plugins

## Build Qt and essentials
### Qt
Before Qt can be built, couple of system paths and environment variable have to be specified. In control panel > system, go to Advanced system settings and click on Environment Variable. Create 2 new variables with the values as shown below:

    QTDIR=<your Qt path>\4.8.6
    QMAKESPEC=win32-msvc2013

Then add this path to your PATH variable,

    <your Qt path>\4.8.6\bin

so that your system knows where to find qmake.

Open VS2013 x64 Native Tools Command Prompt and navigate to `<your Qt path>\4.8.6`. Configure Qt with the following line:

    configure -debug-and-release -opensource -platform win32-msvc2013

Once the configuration is complete, input `nmake` to initiate the build process. If you have jom in your Qt path, it can be used to speed up building Qt. In such case, input `..\jom\jom.exe -j N` instead of `nmake`, where N refers to the number of CPU cores you wish to utilize, the larger the faster. jom is a clone of nmake that supports multiple independent commands in parallel. It can be downloaded from [here](http://download.qt.io/official_releases/jom/). 

After the build process is finished, input `qmake -v` to see if your VS2013 recognizes qmake. This command should return the version number of qmake. If not, an error message saying "qmake is not recognized internal or external command" will show. It can happen when you play with different versions of Qt on the same machine. Navigate to `C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin\amd64` and run `vcvars64.bat` to force VS2013 to have all environment variables settled. **It is necessary to have VS2013 recognize qmake for that Vaa3D and all plugins are created in Qt project format, and VS2013 needs qmake to generate proper visual studio project files so that they can be compiled**.

### Boost
We use Boost1.57.0. It can be found at `<your Vaa3D path>\vaa3d_tools\v3d_main\common_lib\src_packages\boost_1_57_0.tar.gz`. Extract the **boost_1_57_0** folder from the zip file and navigate into it. Input `bootstrap` to start Boost.Build engine. Then use the following line to build boost libraries:

    bjam --toolset=msvc-12.0

Tool set specifying is not necessary. However, it could automatically switch to different compiler even in the VS2013 command prompt instance if you have used other compiler to build boost before. This results in the libraries mistakenly generated and will fail Vaa3D build later on.

Copy the whole **boost** folder to `v3d_main\common_lib\include` after build finishes.

### TIFF
tiff4.0.2.tar.gz is provided in the same place along with boost. Should you wish to use later TIFF library version, please find this page to [download](http://download.osgeo.org/libtiff/). 4.0.2 and above have all been tested and work fine with Vaa3D. 

Open CMake gui, put the path of **tiff-4.0.2** folder in both 'Where is the source code:' and the same in 'Where to build the binaries:' fields. Click Configure, select Visual Studio 12 2013 Win64 as the generator, and then click Generate. In the same folder, **ALL_BUILD.vcxproj** will be generated. Open it with VS2013, make sure it's configured Release and x64 as the platform, then build the solution.

After build, copy all headers(.h) in `tiff-4.0.2\libtiff` to `v3d_main\common_lib\include`.

### Newmat
Newmat libraries allow us to manipulate a variety of types of matrices with standard matrix operations, and is very useful for Vaa3D. It too requires users to build with their own compiler for correct symbol liking in later stage. One can generate the library with the same manner as TIFF. After build, rename the newly generated **newmat11.lib** in `<your Vaa3D path>\v3d_external\v3d_main\jba\newmat11\Release` to **libnewmat.lib**, and then replace the original **libnewmat.lib** in `<your Vaa3D path>\v3d_external\v3d_main\common_lib\winlib64` with the new one.

### FFTW
Make sure fftw3.h is in `v3d_main\common_lib\include`. If not, unzip fftw-3.1.2.tar.gz file in `v3d_main\common_lib\src_packages` and then copy fftw3.h from `fftw-3.1.2\api` to `v3d_main\common_lib\include`. Plugins like istitch rely on the fftw library.

## Configure and build Vaa3D
1. Navigate to `<your Vaa3D path>\v3d_external\v3d_main\v3d`
2. Run `qmake -tp vc vaa3d_msvc.pro`. This command creates a MS Visual Studio 2013 project file **vaa3d_msvc.vcxproj** in `v3d_main\v3d`.
3. Open vaa3d_msvc.voxproj with VS2013, configure it Release with x64 platform.
4. Open vaa3d_msvc project property pages:
 * Under Linker > Gerneral, add this line to Additional Library Directories to make boost libraries accessible:

        `..\common_lib\src_packages\boost_1_57_0\stage\lib`

 * Under Linker > Input > Additional Dependencies, add the following 3 libraries:

       `..\common_lib\winlib64\libhdf5.lib`
       
       `..\common_lib\winlib64\libszip.lib`

       `..\common_lib\winlib64\libzlib.lib`

 * Under C/C++ > Additional Include Directories, add the line below to allow Vaa3D to make use of HDF5:

       `..\common_lib\include\hdf5-win64`

5. Now build the solution.

## Build plugins
Execute the following commands in the Visual Studio command prompt:

    cd <your Vaa3D path>\v3d_external\released_plugins_more
    build_plugindemo_msvc.bat
    cd <your Vaa3D path>\vaa3d_tools\released_plugins
    build_plugindemo_msvc.bat

## Run Vaa3D
* Copy vaa3d_msvc.exe from `<your Vaa3D path>\v3d_external\v3d_main\v3d\release` to `<your Vaa3D path>\v3d_external\bin`.
* Some dynamic Qt libraries are required to run Vaa3D. Copy **QtCore4.dll**, **QtGui4.dll**, **QtNetwork4.dll**, **QtOpenGL4.dll** and **QtXml4.dll** from `<your Qt path>\4.8.6\bin` to `<your Vaa3D path>\v3d_external\bin`.
* Enjoy!