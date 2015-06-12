Here are the step-by-step instructions (thanks to Mark Bolstad):
* 1. CMake needs to be installed and in your path ( anything in the 3.x series should work. 2.9.x should but wasn’t tested)
* 2.  VS 2013 (community/free version) [download] (https://www.visualstudio.com/downloads/download-visual-studio-vs)
* 3. A compiled 64-bit version of Qt 4.8.6 (older versions should still work if they compile with VS2013)
[how to build qt 4.8.6 with vs2013](https://dootaini.wordpress.com/2014/12/11/building-qt-4-8-6-x64-on-windows-with-vs2013-so-that-it-works-on-win7/) 
* 4. A bare minimum minGW install (the default plus msys, no compilers are necessary)
* 5. open a VS 2013 x64 native compile command shell
* 6. cd to c:\MinGW\MSYS\1.0
* 7. run msys.bat. This opens a mingw shell.
* 8. in mingw sheel, add qt path to system path variable: 
``export PATH=C:/Qt/<your qt version>/bin:$PATH``
* 8. cd to the v3d_external directory ( note that the path to the v3d folder needs to be short to avoid long-path errors. Suggest to directly put v3d source code in C:) 
* 9. run ./build.cmake -platform windows-x86_64 install (add -h5j before the install command if you want to build the HDF5 container containing FFMPEG compressed stacks. FYI, on the other platforms (os x, linux) it auto detects the OS, but running under mingw makes the script think it 32-bit windows)
* 10. It’ll print “Done” when finished. If it fails, there will be an “all_build.txt” file in build_windows-x86_64 directory that shows the compile output.
