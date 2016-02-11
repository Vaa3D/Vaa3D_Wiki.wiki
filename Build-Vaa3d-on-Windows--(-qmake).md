<hr />
<i>for Windows</i><br><br>

<ol>Check out Vaa3D source code from github<br>
</ol><blockquote><a href='https://github.com/Vaa3D/v3d_external.git'>https://github.com/Vaa3D/v3d_external.git</a></blockquote>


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

<h2><font color='blue'>Alternate Vaa3D build system using CMake</font></h2>
<h3>Advantages of CMake</h3>

In addition to the shell script/qmake based build system described above, there is a parallel build system based on CMake.  Some of the differences between the qmake and CMake build system are as follows:<br>
<br>
<ul><li>CMake does an "out of source" build by default, meaning that generated files such as object files, binaries, and machine-generated sources are not mixed together in the same directories as the original source code.  Some developers find this approach to be tidier.<br>
</li><li>The same CMake build scripts will work on Windows, Mac, and Linux.  That "build.macx" script in the qmake VAA3D build system is specific to Mac computers.<br>
</li><li>CMake is used with its allied tool CPack to conveniently create platform-specific installers.  This can help create an aura of professionalism.  For example, on the Mac the installer creates a .dmg file that, when opened, shows a license agreement, followed by a convential drag-this-app-to-the-Applications-folder Finder window.<br>
</li><li>The current CMake build system requires the build user to manually build some third party libraries.  This is not so much a fundamental difference between CMake and the build.macx script, as a historical accident of me not having yet written the CMake code to build those libraries automatically.<br>
</li><li>The current CMake build system creates Universal fat binaries that run on both 32-bit and 64-bit Mac systems.  This is one of several ways that the CMake-produced binaries are a bit more portable than the qmake-produced binaries.  Again, this is a historical difference between the two build systems, not a fundamental one.</li></ul>

<h3>Prerequisites for building Vaa3D using CMake on Windows</h3>

<blockquote>Use some Windows machine, where we have already installed all of the prerequisites.</blockquote>

<ol><li>Install Visual Studio 2010 Professional.  You need the "Professional" version to be able to build 64-bit binaries.  NeuronAnnotator needs to be built in 64-bit mode.<br>
</li><li>Install CMake. CMake is the meta build system we use for Vaa3D.  Instead of using qmake.<br>
</li><li>Install git.  You can search for a convenient graphical git source control client for Windows.<br>
</li><li>Install 7zip.  7zip is a great free tool for unpacking zip, gz, and tar files on Windows.<br>
</li><li>Install NSIS.  NSIS is a free Windows installer maker.  Building the PACKAGE target in our Visual Studio project will create an NSIS Vaa3D installer.<br>
</li><li>Install Perl.  Make sure perl is on your PATH.  I like to use Path Editor to manipulate the Windows path.  Perl is needed for the Qt build from source process.<br>
</li><li>Install fftw.  Don't forget to create the lib files (i.e. follow the directions).  This fast Fourier transform library is used by the Vaa3D istitch plugin.  Add the fftw library location to your PATH.<br>
</li><li>Install Qt version 4.7.4 built using MSVC10 in 64-bit mode.  You probably need to build it yourself, unless you can find it here or here.  Last time I looked, those sites only had binaries for 32-bit platforms, or for MSVC2008.  You need 64-bit MSVC2010.<br>
</li><li>Unpack the qt source code exactly where you want the binaries to end up.  Because the qmake tool remembers where it was built, and expects to still be there.  Probably build it under "C:\Qt\4.7.4_x64_MSVC2010\"  <a href='ftp://ftp.qt.nokia.com/qt/source/qt-everywhere-opensource-src-4.7.4.zip'>ftp://ftp.qt.nokia.com/qt/source/qt-everywhere-opensource-src-4.7.4.zip</a>
<ul><li>Put the new Qt bin folder on your PATH.<br>
</li><li>Launch the "Visual Studio x64 Win64 Command Prompt" from Start->Microsoft Visual Studio 2010->Visual Studio Tools->Visual Studio x64 Win64 Command Prompt</li></ul></li></ol>

<pre><code>            Follow the build instructions at http://doc.qt.nokia.com/4.7-snapshot/install-win.html.<br>
            cd \Qt\4.74_x64_MSVC2010<br>
            configure<br>
            nmake<br>
</code></pre>


<h3>Process for building Vaa3D using CMake</h3>

<ol><li>Check out Vaa3D source code from the github repository.  URL:<br>
<pre><code>https://github.com/Vaa3D/v3d_external.git<br>
</code></pre>
</li><li>(Windows) Inside the Vaa3D v3d_main/common_lib/src_packages/ folder,<br>
<ul><li>unpack boost_1_46_0.tar.gz to create the folder boost_1_46_0/ (using 7zip).<br>
</li><li>unpack version 4.0.1 libtiff source code <a href='http://download.osgeo.org/libtiff/tiff-4.0.1.zip'>http://download.osgeo.org/libtiff/tiff-4.0.1.zip</a> to create the folder tiff-4.0.1/<br>
</li></ul></li><li>Create folder "build_cmake" under your top level vaa3d folder.<br>
</li><li>Install Qt if you have not done so already: <a href='http://qt.nokia.com/downloads'>http://qt.nokia.com/downloads</a>)<br>
</li><li>Install cmake if you have not done so already: <a href='http://www.cmake.org/cmake/resources/software.html'>http://www.cmake.org/cmake/resources/software.html</a>
</li><li>Launch the CMake GUI and set the source directory to the development dir, and set the build directory to the build_cmake folder you created in step 2.<br>
</li><li>For Mac OS X 10.8+, please set   CMAKE_CXX_FLAG = -stdlib=libstdc++  ( to avoid QT related errors).<br>
</li><li>Press the "Configure" button.  On Mac, select "Unix Makefiles" as the generator type, when prompted.  (Even if you use Eclipse IDE, select "Unix Makefiles"; trust me).  Troubleshoot any error or warning messages that appear.  This is the point where you might need to manually build some libraries.  Look over the displayed parameter values.<br>
</li><li>Keep pressing "Configure" until the "Generate" button becomes enabled.  Press Generate.<br>
</li><li>(Windows) Open the new Vaa3D.sln file in the build_cmake folder with Visual Studio 2010 Professional.  In the combobox pulldowns on the toolbar, select "Release" mode and "x64" platform.  In the Solution Explorer panel on the left, right click the ALL_BUILD rule and select "Build".  When that completes, right click the v3d target, and select "Set as Startup Project".  Now type "ctrl-F5" to launch Vaa3D from the IDE.<br>
</li><li>(Mac and Linux) Manually build VAA3D for the first time by opening a Terminal, cd to the build_cmake directory you created, and type "make".<br>
</li><li>Configure your IDE to build VAA3D by issuing the "make" command in the build_cmake directory.<br>
</li><li>(Mac and Linux) If you use Eclipse IDE, follow the instructions at <a href='http://www.itk.org/Wiki/CMake:Eclipse_UNIX_Tutorial'>http://www.itk.org/Wiki/CMake:Eclipse_UNIX_Tutorial</a>, under "Option 2".  Also install the CMake Editor plugin, to get nice CMake syntax highlighting.<br>
</li><li>Build the "package" target to make an installer for your platform.  On linux and Mac, "make package" at the command line.  On windows, build the PACKAGE target in Visual Studio.