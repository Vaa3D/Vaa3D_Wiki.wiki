<hr />

This is an instruction to build a **64-bit** Vaa3D and its plugins on **Windows**, using **QMake** and **MS Visual Studio 2010**.


<h3><font color='blue'>Open a 64-bit command prompt</font></h3>
Open "Visual Studio 2010 x64 Win64 Command Prompt" (for 64bit building) window. 

**Note: All commands throughout the instruction are meant to be executed in this command prompt.**

<h3>Download Vaa3D Source Code</h3>
Check out source code from github code repositories, one for main Vaa3D code and one for released plugins. You can follow the instructions for both Vaa3D program and its default plugins. Choose one of the below approaches at your convenience.

First, enter the directory where you want Vaa3D to be installed.

_Approach 1_ – via git commands

Make sure you have GIT installed.
If not, it can be downloaded here: https://git-scm.com/downloads.

<pre><code>git clone --recursive https://github.com/Vaa3D/v3d_external.git<br>
git clone https://github.com/Vaa3D/vaa3d_tools.git<br>
</code></pre>

_Approach 2_ – via GitHub Desktop GUI

Alternatively, you can clone both "v3d_external" and "vaa3d_tools" via GitHub Desktop, which can be obtained at: https://desktop.github.com/ .


<h3>Setup Symbolic Directory links for Building Plugins</h3>
The majority of the plug-ins are contained in the vaa3d_tools folder that you previously downloaded. They are separated from the rest of the Vaa3D code. Thus it is necessary to link QMake to these program. To do this, the following links need to be set up. 

Note: these links are not necessary if you plan to use CMake. However, many of the plug-ins require QMake to build, hence using QMake is more recommended.

Here we use 'PATH' to indicate the path to where the Vaa3D code is stored. Make sure you have this variable set up accordingly to your local machine. Then run the following lines of code in the command prompt window:

    cd PATH\vaa3d_tools
    mklink /j  v3d_main ..\v3d_external\v3d_main
    mklink /j  bin ..\v3d_external\bin
    cd ..\v3d_external
    mklink /j  released_plugins_more  ..\vaa3d_tools\released_plugins

<h3>Prepare the pre-requisites</h3>

<h4>Microsoft Visual Studio 2010</h4> 

Note: If there exists a newer version of Visual Studio in your system, you must have **VS2010 SP1** installed in order to properly build Qt from VS2010 command prompt.

<h4>Qt</h4>

* Download the source code of Qt 4.7.2 from http://download.qt.io/archive/qt/4.7/qt-everywhere-opensource-src-4.7.2.zip and uncompress it.
* Copy contents of the folder "qt-everywhere-opensource-src-4.7.2" to the directory where you intend to install Qt. In our case this is "C:\Qt\4.7.2".
* Set up environmental variables
<pre><code>QTDIR=C:\Qt\4.7.2
QMAKESPEC=win32-msvc2010
</code></pre>
* Update PATH variable to include `%QTDIR%\bin`.
* Download the latest version of jom at: http://download.qt.io/official_releases/jom/jom.zip. 
* Extract jom files to "C:\Qt\jom" folder
* Run following commands in it (every line is a different command: type it then press Enter):
<pre><code>cd c:\Qt\4.7.2
configure -debug-and-release -opensource -platform win32-msvc2010
..\jom\jom.exe -j N
</code></pre>
Where N is number of CPU cores you want to utilize for Qt compilation. Larger is better. (If not using jom, just input `nmake` to proceed.) For more information on building Qt, please refer to http://www.holoborodko.com/pavel/2011/02/01/how-to-compile-qt-4-7-with-visual-studio-2010/.

<h4>Boost library</h4>

A zipped version of boost should exist in the following place: `PATH\vaa3d_tools\v3d_main\common_lib\src_packages\boost_1_46_0.tar.gz`. If boost is not present, you can download it from http://www.boost.org/users/download/#history. Note: You can choose newer version of boost. Our test is up to 1.57.0 at the moment.

After decompressing the boost library, in the Visual Studio Command prompt navigate to the uncompressed boost folder and then execute the following lines:

    bootstrap
    bjam

**Note:** If you have previously used other version of VS tool to build boost, it will automatically switch to your last settings. In case that it happens, you need to specify tool set to have boost built with desired VS compiler version: `bjam --toolset=msvc-10.0`.

Copy the **"boost" folder** into `v3d_main\common_lib\include` after boost is successfully built. 

<h4>TIFF library</h4>

A zipped version of the TIFF library should exist in the following place: `PATH\vaa3d_tools\v3d_main\common_lib\src_packages\tiff-4.0.2.tar.gz`. If the tiff library is not present, you can download it from http://download.osgeo.org/libtiff/ Note: You can choose newer version of TIFF library. Our test is up to 4.0.6 at the moment.

After decompressing the package to PATH\vaa3d_tools\v3d_main\common_lib\src_packages\ navigate to your tiff folder in VS command prompt, then execute the following lines to build the library:

    nmake /f makefile.vc clean
    nmake /f makefile.vc

Copy all the **tiff header (.h) files** from the "tiff-4.0.2\libtiff" folder directly into "v3d_main\common_lib\include".

<h4>FFTW library</h4>

Make sure you have fftw header file (fftw3.h) in `v3d_main\common_lib\include` folder. If not, first uncompress the fftw-3.1.2.tar.gz file in the "v3d_main\common_lib\src_packages" folder in the same manner as the boost and tiff libraries. You then can copy **fftw3.h** from **fftw-3.1.2\api** to **v3d_main\common_lib\include**. Plugins like istitch rely on the fftw library.

<h4>libnewmat library</h4>

* Go to `PATH\v3d_external\v3d_main\common_lib\winlib64`, replace the original libnewmat.lib by renaming **libnewmat_VS2010.lib** to **libnewmat.lib**. 

<h4>HDF5 library</h4>

Depending on individual case, an error regarding “cannot find inttypes.h” might occur during the build process of Vaa3D. To prevent this, download  it from https://code.google.com/archive/p/msinttypes/downloads and put it in the HDF5 header folder, which is at `PATH\vaa3d_tools\v3d_main\common_lib\include\hdf5`.

<h3>Build Vaa3D</h3>

* Enter "PATH\v3d_external\v3d_main\v3d" folder.
* Run `qmake -tp vc vaa3d_msvc.pro`. This command creates a MS Visual Studio 2010 project file " vaa3d_msvc.vcxproj" in "v3d_main\v3d" folder.
* Use MS Visual Studio 2010 to open **vaa3d_msvc.vcxproj**.
* Under Build -> Configuration Manager:
  * Choose building in "Release" mode in MS Visual Studio 2010.
  * Choose building in "x64" (for 64bit building) mode in vaa3d_msvc Property Pages (by right-click v3d_msvc project icon in the left column in workspace in MS Visual Studio 2010) or just on the toolbar. If “x64” mode does not exist, create one by choosing 'New' and then copying the previous configuration settings.
* Before running, make sure your boost library directory is correctly specified in project settings: 
    * Properties > Linker > General > Additional Library Directories, check and set your boost version accordingly: **..\common_lib\src_packages\boost_1_<YOUR_BOOST_VERSION_NUMBER>_0\stage\lib**

**_If you are using boost 1.46.0, no changes need to make here._**

  * Now hit build button to start building process.

<h3>Build plugins</h3>
Execute the following commands in the Visual Studio Command Tool:
<pre><code>cd PATH\v3d_external\released_plugins_more
build_plugindemo_msvc.bat
cd PATH\vaa3d_tools\released_plugins
build_plugindemo_msvc.bat
</code></pre>

<h3>Run Vaa3D</h3>

* Now Vaa3D has been built. You can find the executable from the location `v3d_main\v3d\release\vaa3d_msvc.exe`. Copy it to `\v3d_external\bin`.

* To run the executable, you will have to make the dependency Qt library files etc available to it. Copy **QtCore4.dll**, **QtGui4.dll**, **QtNetwork4.dll**, **QtOpenGL4.dll**, **QtXml4.dll** from `C:\Qt\4.7.2\bin` to `\v3d_external\bin`.

* Happy Vaa3Ding!
