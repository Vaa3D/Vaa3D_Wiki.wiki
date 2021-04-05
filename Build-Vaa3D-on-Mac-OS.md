# <font color='red'>Build From Source</font>

## <font color='blue'> PREREQUISITES: Qt and C++ compilier </font>

You should have both Qt and C++ compiler ready on your system.

You can get Qt from

```
http://qt-project.org/downloads
```

---

_Supported Qt versions_<br><br>
Note, some of the newer versions of Qt (e.g. Qt 4.8.7 +) might not be compatible with some of operating systems (e.g. Mac 10.10). To avoid these problems, you can download a relatively stable  Qt version, e.g. 4.8.6, from the following link.<br>
<br>
<pre><code>https://download.qt.io/archive/qt/<br>
</code></pre>

In case you cannot compile the required Qt library with the latest Command Line Tools (XCode 6.0 or higher), you can grab a pre-compiled binary library, which has been tested for most common OS platforms using the  qmake and shell script (when building using CMake, qt 4.7.1 may not work with some of the default c++ compilers, for example Mac OS X 10.9.5 and its LLVM 3.5) ,  as follows:<br>
<br>
<hr />

1. (Mac only ) Download the precompiled Qt 4.7.1 library from <a href='https://home.penglab.com/tmp/qt7.tar.gz'>this</a> link<br>
<br>
2. Unpack it to <code>/usr/local/Trolltech</code> such that your qmake path is <code>/usr/local/Trolltech/Qt-4.7.1/bin/qmake</code>.<br>
<br>
3. Permanently add your qmake path to the system path:<br>
<ul><li>open the Terminal and go to your <code>home</code> directory<br>
</li><li>create (or edit) the <code>.bash_profile</code> file with a command line editor (e.g. <code>nano</code>)<br>
<pre><code>  nano .bash_profile<br>
</code></pre>
</li><li>add the line<br>
<pre><code>  export PATH="/usr/local/Trolltech/Qt-4.7.1/bin:$PATH"<br>
</code></pre>
</li></ul><blockquote>which declares the new location <code>/usr/local/Trolltech/Qt-4.7.1/bin</code> as well as the original path declared as <code>$PATH</code>.<br>
</blockquote><ul><li>save the file in <code>nano</code> by clicking <code>control+o</code> and confirming the name of the file is <code>.bash_profile</code> by hitting return. And the <code>control+x</code> to exit <code>nano</code>
</li><li>relaunch the Terminal and check that your <code>qmake</code> works by typing<br>
<pre><code>  qmake --version<br>
</code></pre>
</li></ul><blockquote>which should produce<br>
<pre><code> QMake version 2.01a<br>
 Using Qt version 4.7.1 in /usr/local/Trolltech/Qt-4.7.1/lib<br>
</code></pre></blockquote>



<b>Note</b>:<br>
<br>
For those who have installed Qtlib using Qt Installer directly, and at the same time also have other Qt versions installed, the computer might be messed up in a way it might not be clear which Qt library would be linked during building.  To resolve the issue, one can revise the  corresponding building script (build.macx for Mac and build.linux for Linux) by adding the following statements at the beginning (let's use Qt 4.7.1 as an example)<br>
<br>
<pre><code>QT4=&lt;QT_4.7.1_PATH&gt;<br>
PATH=$QT4/bin:$PATH<br>
QMAKESPEC=$QT4/mkspecs/&lt;spec&gt;<br>
</code></pre>

Here <QT_4.7.1_PATH> is the placeholder for the directory where Qt 4.7.1 is installed and <code>&lt;spec</code>> is the placeholder for specification. For example, <code>&lt;spec</code>> can be macx-g++ for Mac OS and linux-g++ for Linux, depending on what C++ complier you want to use.<br>
<br>
<br>
<br>
<hr />



<h2><font color='blue'>Download Source Code and Build  </font></h2>

You need to check out source code from two  github code repositories, one for main Vaa3D code and one for some released plugins. You can following the instructions for both Vaa3D program and its default plugins.<br>

<h3>Vaa3D Source Download</h3>
<pre><code>git clone --recursive https://github.com/Vaa3D/v3d_external <br>
git clone https://github.com/Vaa3D/vaa3d_tools <br>
git submodule update --init --recursive <br>
</code></pre>


<h3>Setup Symbolic Directory links for Building Plugins</h3>
The vaa3d_tools contains the majority of the plugins. The plugin sources are separated from the trunk, so in order to build the plugins in vaa3d_tools into the main program using QMake (If you are using CMake, you don't need to set up the folder cross linkes, you could configure the install directories during CMake configuration time. However, many of the existing plugins can only be built with QMake right now.) The following folder setting needs to be done:<br>
<br>
<hr />


<pre><code>cd vaa3d_tools<br>
ln -s ../v3d_external/v3d_main v3d_main<br>
ln -s ../v3d_external/bin bin<br>
cd ../v3d_external<br>
ln -s ../vaa3d_tools/released_plugins released_plugins_more<br>
</code></pre>



<h3>Build Instructions</h3>
<hr />
<pre><code><br>
# for 64 bit builds, use -m 
./build.macx -m -j4  <-B> <br>
# for 32 bit builds, use -n 
./build.macx -n -j4  <-B> <br>
</code></pre>

The last few lines create symbolic links for necessary header files and output plugins.<br>
<br>
You may replace the "-j4" using "-j8", "-j2", or "-j16", depending on how many CPU cores your have on your machine. Note that the "make" command on some systems (e.g. Ubuntu) may not recognize the "-j" parameter. In such as case, you can just run "build.macx" without that parameter.<br>

## Other Issues

### For Qt4.7.1 to support c++11

(A) Modify the following 3 files within Qt-4.7.1 to support c++11.
***
1. Qt-4.7.1/include/QtCore/qobjectdefs.h
change the LINE 217 to the following:
<pre><code>
#if __cplusplus >= 201103L || (__cplusplus < 200000 && __cplusplus > 199711L)
# define QLOCATION "\0" __FILE__ ":" QTOSTRING(__LINE__)
#else
# define QLOCATION "\0"__FILE__":"QTOSTRING(__LINE__)
#endif
</code></pre>

2. Qt-4.7.1/include/QtCore/qplugin.h
change the LINE 112 to the following:
<pre><code>
#if __cplusplus >= 201103L || (__cplusplus < 200000 && __cplusplus > 199711L)
#define Q_PLUGIN_VERIFICATION_DATA \
static const char qt_plugin_verification_data[] = \
"pattern=""QT_PLUGIN_VERIFICATION_DATA""\n" \
"version=" QT_VERSION_STR "\n" \
"debug=" QPLUGIN_DEBUG_STR "\n" \
"buildkey=" QT_BUILD_KEY;
#else
#  define Q_PLUGIN_VERIFICATION_DATA \ 
static const char qt_plugin_verification_data[] = \
"pattern=""QT_PLUGIN_VERIFICATION_DATA""\n" \
"version="QT_VERSION_STR"\n" \
"debug="QPLUGIN_DEBUG_STR"\n" \
"buildkey="QT_BUILD_KEY;
#endif
</code></pre>

3. Qt-4.7.1/mkspecs/common/mac-g++.conf
<pre><code>
replace all “-mmacosx-version-min=10.5” with “-mmacosx-version-min=10.7”
</code></pre>
(B) uncomment the following lines in v3d64.pro:

***

    #QMAKE_CXXFLAGS += -std=c++11 -stdlib=libc++ -Wno-c++11-narrowing
    #LIBS += -lc++

