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

Prepare the pre-requisites

