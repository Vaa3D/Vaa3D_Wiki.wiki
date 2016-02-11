# This page NEEDS TO BE Tested and UPDATED

Here are the step-by-step instructions (thanks to Mark):

* 1.CMake needs to be installed and in your path ( anything in the 3.x series should work. 2.9.x should but wasn’t tested)

* 2.**Visual Studio 2013** (community/free version) [download] (https://www.visualstudio.com/downloads/download-visual-studio-vs). (VS 2008+ are recommended)

* 3.A compiled 64-bit version of Qt 4.8.6 (older versions should still work if they compile with VS2013)
[how to build qt 4.8.6 with vs2013](https://dootaini.wordpress.com/2014/12/11/building-qt-4-8-6-x64-on-windows-with-vs2013-so-that-it-works-on-win7/) 

* 4.A bare minimum minGW install (the default plus msys, no compilers are necessary)

* 5.In your VS 2013 x64 native compile **command shell**:
``` 
    cd c:\MinGW\MSYS\1.0
    msys.bat
```
  This opens a MinGW shell.

 * 6. in the mingw shell, add qt path to system path variable: 

```
   export PATH=C:/Qt/<your qt version>/bin:$PATH
```

 * 7. Download the source code into your local machine
```
    svn co svn co https://svn.janelia.org/penglab/projects/vaa3d/trunk  v3d_external
    cd v3d_external
```

 Note that the path to the v3d_external folder needs to be short to avoid too-long-path errors.

* 8.Start to generate the VS solution file:
```
 ./build.cmake -platform windows-x86_64 install
```
 Your visual studio will automatically start up and it's recommended to change the configuration type from "Debug" to "Release" to optimize run time speed. Then build your vaa3d in VS. 
 Add -h5j before the install command if you want to build the HDF5 container containing FFMPEG compressed stacks.
 
* 9.It’ll print “Done” when finished. If it fails, there will be an “all_build.txt” file in build_windows-x86_64 directory that shows the compile output.
