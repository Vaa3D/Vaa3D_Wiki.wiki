# <font color='red'>Build From Source</font>

## <font color='blue'> PREREQUISITES: Qt and C++ compilier </font>

You should have both Qt and C++ compiler ready on your system.

You can get Qt from

```
http://qt-project.org/downloads
```

---

_Supported Qt versions_<br><br>
Note, some of the newer versions of Qt (e.g. Qt 4.8.7 +) might not be compatible with some of operating systems . To avoid these problems, you can download a relatively stable  Qt version, e.g. 4.8.6, from the following link.<br>
<br>
<pre><code>https://download.qt.io/archive/qt/<br>
</code></pre>


1.  Download the precompiled Qt 4.7.3 library from <a '>this</a> [link](https://drive.google.com/file/d/1roJ4OnHkYxUU9Kp_ZgUFoizI9Vv_lW5M/view?usp=sharing)<br>
<br>
2. Unpack it to <code>/usr/local/Trolltech</code> such that your qmake path is <code>/usr/local/Trolltech/Qt-4.7.3/bin/qmake</code>.<br>
<br>
3. Permanently add your qmake path to the system path:<br>
<ul><li>open the Terminal and go to your <code>home</code> directory<br>
</li><li>create (or edit) the <code>.bash_profile</code> file with a command line editor (e.g. <code>nano</code>)<br>
<pre><code>  nano .bash_profile<br>
</code></pre>
</li><li>add the line<br>
<pre><code>  export PATH="/usr/local/Trolltech/Qt-4.7.3/bin:$PATH"<br>
</code></pre>
</li></ul><blockquote>which declares the new location <code>/usr/local/Trolltech/Qt-4.7.3/bin</code> as well as the original path declared as <code>$PATH</code>.<br>
</blockquote><ul><li>save the file in <code>nano</code> by clicking <code>control+o</code> and confirming the name of the file is <code>.bash_profile</code> by hitting return. And the <code>control+x</code> to exit <code>nano</code>
</li><li>relaunch the Terminal and check that your <code>qmake</code> works by typing<br>
<pre><code>  qmake --version<br>
</code></pre>
</li></ul><blockquote>which should produce<br>
<pre><code> QMake version 2.01a<br>
 Using Qt version 4.7.3 in /usr/local/Trolltech/Qt-4.7.3/lib<br>
</code></pre></blockquote>



<b>Note</b>:<br>
<br>
For those who have installed Qtlib using Qt Installer directly, and at the same time also have other Qt versions installed, the computer might be messed up in a way it might not be clear which Qt library would be linked during building.  To resolve the issue, one can revise the  corresponding building script located inside the v3d_external repository (see the download instructions in the next session): v3d_external/build.macx for Mac and v3d_external/build.linux for Linux, by adding the following statements at the beginning (let's use Qt 4.7.3 as an example)<br>
<br>
<pre><code>QT4=&lt;QT_4.7.3_PATH&gt;<br>
PATH=$QT4/bin:$PATH<br>
QMAKESPEC=$QT4/mkspecs/&lt;spec&gt;<br>
</code></pre>

Here <QT_4.7.3_PATH> is the placeholder for the directory where Qt 4.7.3 is installed and <code>&lt;spec</code>> is the placeholder for specification. For example, <code>&lt;spec</code>> can be macx-g++ for Mac OS and linux-g++ for Linux, depending on what C++ complier you want to use.<br>

### Things to do for Ubuntu
To compile Vaa3D on Ubuntu 16+ ([How to install ubutu16.04](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/How-to-install-Ubuntu-16.04)), your GCC should be downgraded to GCC4.8 to be compatible with the ITK packages used in Vaa3D. 
```
$ sudo apt-get install gcc-4.8
$ sudo apt-get install g++-4.8
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 40 --slave /usr/bin/g++ g++ /usr/bin/g++-4.8
```
To make sure `opengl-dev` is installed
```
$ sudo apt-get install mesa-common-dev
$ sudo apt-get install libglu1-mesa-dev
```
To successfully build terafly on Ubuntu16, you may also need to install the libhdf5-dev
```
sudo apt-get install libhdf5-dev
```

### Things to do for Centos/Fedora
Note that for some Redhat based systems, such as CentOS ([How to Install CentOS 7](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/Install-Centos-7)), the standard OpenGL and GLUT library files might be missing. Thus Vaa3D might have some trouble to be built. You may need to run the following commands (or sth similar) to first get these files (also note that you may need to do this even before Qt is built and installed, as on Linux the OpenGL support in Qt is dependent on the status of the operating system)<br>
<br>
<pre><code>yum install freeglut<br>
yum install mesa-libGL-devel mesa-libGLU-devel<br>
</code></pre>

On a fresh Linux (e.g. CentOS) system, you may not even have git, g++, Xext, etc. You can install them via the following commands:<br>
<pre><code>sudo yum install git<br>
sudo yum install gcc<br>
sudo yum install gcc-c++<br>
sudo yum install libXext-devel.x86_64<br>
sudo yum install libXrender-devel.x86_64<br>
sudo yum install libpng12-devel.x86_64<br>
</code></pre>

In case you don't know the exact names of the missing system library files, you can try to search using the following command (for the xext example) to figure out the exact name(s).<br>
<pre><code>sudo yum search  xext<br>
sudo yum whatprovides xext<br>
</code></pre>
<hr /><br><br><br>

<h2><font color='blue'>Download Source Code and Build  </font></h2>

You need to check out source code from github code repositories, one for main Vaa3D code and one for some released plugins. You can following the instructions for both Vaa3D program and its default plugins.<br>
<br>
First, make sure you have <a href='https://en.wikipedia.org/wiki/Git_%28software%29'>GIT</a> installed.<br>
<br>
<h3>Vaa3D Source Download</h3>
** Please use "--recursive" to clone the terafly submodule.
<pre><code>git clone --recursive  https://github.com/Vaa3D/v3d_external.git  <br>
git clone https://github.com/Vaa3D/vaa3d_tools.git<br>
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

<hr />


<h3>Build Instructions</h3>

<pre><code><br>
./build.linux -j4<br>
</code></pre>


The last few lines create symbolic links for necessary header files and output plugins.<br>
<br>
You may replace the "-j4" using "-j8", "-j2", or "-j16", depending on how many CPU cores your have on your machine. Note that the "make" command on some systems (e.g. Ubuntu) may not recognize the "-j" parameter. In such as case, you can just run "build.linux" without that parameter.<br>
<br>



## Caveat:
After the building,you will see the vaa3d executable under "bin" folder.

But before you run "./bin/vaa3d" executable, please make sure you set the LD_LIBRARY_PATH:
`export LD_LIBRARY_PATH= <your/local/path/to/v3d_external>/v3d_main/common_lib/lib/`

Otherwise you might see the following error:<br>
1 `v3d_external/bin/vaa3d: error while loading shared libraries: libtiff.so.5: cannot open shared object file: No such file or directory`
You can put this line to your .bashrc file to avoid typing when opening a new terminal.<br>
2. error name:<code>libGL.so</code> or <code>libGL.so.1</code><br>
in`/usr/lib64/`folder,there are two links (`libGL.so` and `libGL.so.1`) which link to `libGL.so.1.7.0`.<br>
Sometimes these links may break,so you need to delete these links and link to `libGL.so.1.7.0` again.<br>
<pre><code>
sudo rm /usr/lib64/libGL.so /usr/lib64/libGL.so.1<br>
sudo ln -s /usr/lib64/libGL.so.1.7.0 /usr/lib64/libGL.so<br>
sudo ln -s /usr/lib64/libGL.so.1.7.0 /usr/lib64/libGL.so.1<br>
</code></pre>
<hr />