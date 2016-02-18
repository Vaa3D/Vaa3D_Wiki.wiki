<hr />
<h2><font color='blue'>Download Source Code </font></h2>

You need to check out source code from github code repositories, one for main Vaa3D code and one for some released plugins. You can following the instructions for both Vaa3D program and its default plugins.<br>
<br>
First, make sure you have <a href='https://en.wikipedia.org/wiki/Git_%28software%29'>GIT</a> installed.<br>
<br>
<pre><code>git clone https://github.com/Vaa3D/v3d_external.git<br>
git clone https://github.com/Vaa3D/vaa3d_tools.git<br>
</code></pre>


<h3>Setup Symbolic Directory links for Building Plugins</h3>
The vaa3d_tools contains the majority of the plugins. The plugin sources are separated from the trunk, so in order to build the plugins in vaa3d_tools into the main program using QMake (If you are using CMake, you don't need to set up the folder cross linkes, you could configure the install directories during CMake configuration time. However, many of the existing plugins can only be built with QMake right now.) The following folder setting needs to be done:<br>


<pre><code>cd vaa3d_tools<br>
mklink /j  v3d_main ..\v3d_external\v3d_main<br>
mklink /j  bin ..\v3d_external\bin<br>
cd ..\v3d_external<br>
mklink /j  released_plugins_more  ..\vaa3d_tools\released_plugins<br>
</code></pre>

<h3>Build</h3>
To build Vaa3D (32bit and 64bit) on Windows 7 (64bit) using MS Visual Studio 2008 / Visual C++ Express / etc, please follow the instructions below:<br>
<br>
<br>
<ol><li>Open "Visual Studio 2008 Command Prompt" (for 32bit building) window or "Visual Studio 2008 x64 Win64 Command Prompt" (for 64bit building) window from "MS Visual Studio 2008 -> Visual Studio Tools" menu item in Windows Start menu<br>
</li><li>Make sure you have the correct Qt 32bit or 64bit versions installed, as the "qmake" command below will have an impact of whether x86 or x86_64 (x64) MSVC project files would be generated! (Note: we recommend you use the Qt 4.7.2 binary downloadable from here <a href='https://qt-msvc-installer.googlecode.com/files/qt-win64-opensource-4.7.2-vs2008.exe'>https://qt-msvc-installer.googlecode.com/files/qt-win64-opensource-4.7.2-vs2008.exe</a> as newer versions of Qt for Windows, e.g. 4.8, seemingly has changed the plugin interface which makes our plugins difficult to unload and re-instantiate!)<br>
</li><li>Make sure you have "boost" library header files in the "v3d_main\common_lib\include" folder. If not, you can copy the "boost" folder into "v3d_main\common_lib\include" after you untar the boost_1_46_0.tar.gz file in the "v3d_main\common_lib\src_packages" folder.<br> 
</li><li>Make sure you have libtiff header files in the "v3d_main\common_lib\include" folder. If not, you can extract the all tiff header (.h) files in the "tiff-4.0.2\libtiff" folder after you untar the tiff-4.0.2.tar.gz file in the "v3d_main\common_lib\src_packages" folder.<br>
</li><li>Make sure you have fftw header file (fftw3.h) in  "v3d_main\common_lib\include" folder. If not, you can copy  the header from "fftw_3.3_header" in the "v3d_main\common_lib\src_packages" folder.  Pugins like istitch relies on fftw library.<br>
</li><li>Enter "v3d_main\v3d" folder<br>
</li><li>Run "qmake -tp vc vaa3d_msvc.pro". This command creates a MS Visual Studio 2008 project file "vaa3d_msvc.vcproj" in "v3d_main\v3d" folder<br>
</li><li>Double click "vaa3d_msvc.vcproj" in "v3d_main\v3d" folder and open it in MS Visual Studio 2008<br>
</li><li>Choose building in "Release" mode in MS Visual Studio 2008<br>
</li><li>Choose building in "Win32" (for 32bit building) or "x64" (for 64bit building) mode in vaa3d_msvc Property Pages (by right-click v3d_msvc project icon in the left column in workspace in MS Visual Studio 2008) or just on the toolbar.<br>
</li><li>Choose menu "Build->Build Solution F7" to build the solution. A popup dialog will appear to ask to save solution file for this project. Just click "OK" in this dialog<br>
</li><li>Now Vaa3D has been built. You can find the executable from the location "v3d_main\v3d\release\vaa3d_msvc.exe".<br>
</li><li>To run the executable, you will have to make the dependency Qt library files etc available to it. Thus the simplest way is to download the pre-generated binary package of Vaa3D Windows version, unzip the package, and then use the "vaa3d_msvc.exe" file you have just generated to replace the one (with the same file) in the unzipped package (which already have all dependency files included). Of course, since the pre-generated Vaa3D Windows version may be produced from a different Qt version, a different MSVC version, a different Release or Debug version, and may have different Vaa3D plugins, you need to make sure you have consistent files. A simple way is to rebuild everything using your own local settings, and put the necessary files (see the pre-generated binary package for the file list) under the same folder to run!<br>
</li><li>Note that if a previous MSVC solution file already exists, and you constantly have trouble to link to the latest compiling modules successfully, then you may need to manually delete the previously generated MSVC solution file first, and then use the "vaa3d_msvc.vcproj" following the above instructions!</li></ol>

The building method works for both 32bit and 64bit buildings.<br>
<br>
If you are using Visual Studio 2010, then you may need to rebuild Qt before you build Vaa3D.<br>
<br>
<br>
<h1><font color='red'>Additional Instructions on Building Vaa3D</font></h1>

<h2><font color='blue'>Primary Vaa3D build system using shell script and qmake</font></h2>

The following procedure has been working well for us on Mac.  (For Windows builds, use the cmake build system, described in the next section, below).<br>
<br>
<ol><li>Checkout code from GITHUB Branch Location</li></ol>

<pre><code>    https://github.com/Vaa3D/v3d_external.git<br>
</code></pre>

<ol><li>Start Qt Creator<br>
</li><li>File -> New File Or Project -> Other Project -> Import Existing Project<br>
</li><li>Name the project (for the files) and choose the development dir<br>
</li><li>In Qt Creator, on left select Projects and Remove "make all"<br>
</li><li>Add build step: Command is "./build.macx", Command args are "-m -j4" (some of this comes from the README file of the project)</li></ol>
