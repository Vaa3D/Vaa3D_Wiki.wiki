<hr />
Follow this instruction to build a **64-bit** Vaa3D and its plugins on **Windows**, using **QMake** and **MS Visual Studio 2010**.


<h3><font color='blue'>Open a 64-bit command prompt</font></h3>
Open "Visual Studio 2010 x64 Win64 Command Prompt" (for 64bit building) window from "MS Visual Studio 2010 -> Visual Studio Tools" menu item in Windows Start menu.

Below commands in this instruction should be executed in this command prompt.

<h3>Download Vaa3D Source Code</h3>
You need to check out source code from github code repositories, one for main Vaa3D code and one for some released plugins. You can follow the instructions for both Vaa3D program and its default plugins. Choose one of the below approaches at your convenience.

_Approach 1_ – via git commands
First, make sure you have GIT installed.
** Please use "--recursive" to clone the terafly submodule.
<pre><code>git clone --recursive https://github.com/Vaa3D/v3d_external.git<br>
git clone https://github.com/Vaa3D/vaa3d_tools.git<br>
</code></pre>

_Approach 2_ – via GitHub Desktop GUI
Alternatively, you can clone both "v3d_external" and "vaa3d_tools" via GitHub Desktop, which can be obtained at: https://desktop.github.com/ .


<h3>Setup Symbolic Directory links for Building Plugins</h3>
The vaa3d_tools contains the majority of the plugins. The plugin sources are separated from the trunk, so in order to build the plugins in vaa3d_tools into the main program using QMake (If you are using CMake, you don't need to set up the folder cross linkes, you could configure the install directories during CMake configuration time. However, many of the existing plugins can only be built with QMake right now.), the following folder setting needs to be done:

<pre><code>cd vaa3d_tools
mklink /j  v3d_main ..\v3d_external\v3d_main
mklink /j  bin ..\v3d_external\bin
cd ..\v3d_external
mklink /j  released_plugins_more  ..\vaa3d_tools\released_plugins
</code></pre>

<h3>Prepare the pre-requisites</h3>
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
Where N is number of CPU cores you want to utilize for Qt compilation. Larger is better. 

For more information on building Qt, please refer to http://www.holoborodko.com/pavel/2011/02/01/how-to-compile-qt-4-7-with-visual-studio-2010/.

<h4>Boost library</h4>
* Download boost from https://sourceforge.net/projects/boost/files/boost/1.46.0/. 
* Uncompress boost package in “v3d_external\v3d_main\common_lib\src_packages”.
* Go to the root directory of boost.
* To build boost, type the following commands: 
<pre><code>bootstrap
bjam</code></pre>
For more information on building boost, please refer to http://www.boost.org/doc/libs/1_60_0/more/getting_started/windows.html#simplified-build-from-source.

* Copy the "boost" folder into "v3d_main\common_lib\include".
* (To be done later): In Configuration Properties > Linker > Additional Library Directories, enter the path to the Boost binaries, e.g. "..\common_lib\src_packages\boost_1_46_0\stage\lib"

<h4>TIFF library</h4>
<h4>FFTW library</h4>
<h4>libnewmat library</h4>
<h4>HDF5 library</h4>

<h3>Build Vaa3D</h3>
<h3>Build plugins</h3>
<h3>Run Vaa3D</h3>