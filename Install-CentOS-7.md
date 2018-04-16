# Install from USB flash driver
## PREREQUISITES: USB flash driver,UltraISO and centos7

1.You should have an empty usb flash driver which is better more than 8GB.

2.You should have a software ([UltraISO](https://cn.ultraiso.net/xiazai.html) or any other softwares which have the ability to do so) to burn the CentOs7 system to the usb flash driver.

3.A CentOs system also is needed (you can get the .iso file at this [CentOS7_DVD.iso](http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-DVD-1708.iso)).

## Install Detail:Burn the centos7 system to usb flash driver
1.Install the UltraISO software to another computer after you downloaded the UltraISO.

2.Insert the USB flash driver to the computer which you intend to install the centos system.

3.open the computer and F12 (depend on the model of your computer) to the BIOS setup interface. After that,chose the way to run system from your usb flash driver (better in UEFI model).

4.Make sure the computer to identify the usb flash driver , you need amend something.

chose the first option which is "Install Centos 7" after you enter the installtion interface. 
![install](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/images/install.jpg)
`Install Centos 7`

Then press "Tab" or "e" to
edit the sentence “vmlinuz initrd =initrd.img inst.stage2=hd:LABEL=CentOS\x207... quiet” to 

`"vmlinuz initrd=initrd.img linux dd quiet"`

(in this way, you can find the list of your hardware and the usb flase driver). 

After identify the usb flash driver (sometime "sdb4",sometime "sda4",sometime "sdb-n",whatever),close the computer or press "c" to enter the installtion again. Choose the first option and press "Tab" or "e" again.
![findUSB](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/images/findusb.jpg)
Revise the sentence I mentioned before to

`"vmlinuz initrd=initrd.img inst.stage2=hd:/dev/sdb4 quiet"`
![install_amend](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/images/install_amend.jpg)
and "sdb4" stand for the usb flash driver.

At the last, press "Ctr+x" to continue the intalltion.

5.So far,So good.

After entering the Centos 7 Installtion interface, following the flow of the Installtion (chose language "English" and chose "GNOME Desktop" in sorware selection).

In "Installation destination" section, chose all local standard disks except usb flash drivers,then in "Partitioning",chose "I will configure partitioning" to configure the disks.

in "Manual partitioning" section, remove all the file in disks and click "Click here to create them automatically".

6.Done
After all this , set the password and username.

7.Reboot
### Note
Remember not to pull out the usb flash driver in the first reboot.

After the first reboot,you can pull out the usb flash driver and the centos system is on your computer now!

# Install NVIDIA drivers
1. Download drivers (named Nvidia_file.run) from [here](http://www.nvidia.com/Download/index.aspx?lang=en-us), and select "Linux 64-bit" option. 
2. Update system and build tools. <br>
<pre><code>yum update<br>
yum install kernel-devel kernel-headers gcc make<br>
</code></pre>
3. Blacklist Nouveau
* Edit /etc/default/grub. Append "rd.driver.blacklist=nouveau nouveau.modeset=0"  to “GRUB_CMDLINE_LINUX”
* Generate a new grub configuration to include the above changes.
<pre><code>grub2-mkconfig -o /boot/grub2/grub.cfg<br>
</code></pre>
* Edit or create /etc/modprobe.d/blacklist.conf and append "blacklist nouveau"
* Backup your old initramfs and then build a new one<br>
<pre><code>mv /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r)-nouveau.img<br>
dracut /boot/initramfs-$(uname -r).img $(uname -r)<br>
reboot
</code></pre>
(* Note: if the computer don't have blcklist.conf in /etc/modprobe.d/,you should edit /usr/lib/modprobe.d/dist-blacklist.conf<br>
disable the nvidiafb
<code>#blcklist nvidiafb</code><br>
then append
<pre>
<code>blacklist nouveau<br>
options nouveau modeset=0</code>
</pre>
then backup
<pre>
<code>mv /boot/initramfs-$(uname -r).img /boot/initramfs-$(uname -r)-nouveau.img 
dracut /boot/initramfs-$(uname -r).img $(uname -r) 
</code></pre>
last to `reboot` the computer.
)

4. Install NVIDIA driver<br>
<pre><code>init 3<br>
chmod +x Nvidia_file.run<br>
./Nvidia_file.run<br>
init 5<br></pre>
5. QA<br>
if Error:<br>
<code>The Nouveau kernel driver is currently in use by your system.This....</code><br>
choose **Yes** when the system ask if add the .conf file to disable nouveau .<br>
there will be two file (nvidia-installer-disable-nouveau.conf) added in computer.<br>
path:`/usr/lib/modprobe.d/`<br>
path:`/etc/modprobe.d/`<br>
delete the command or `#` the command<br>
<code>#blacklist nouveau <br>
#options nouveau modeset=0
</code>

# Install office
## install openoffice or wps for linux
you can download wps for linux in [here](http://community.wps.cn/download/).<br>
choose a `.rpm` version file to download.<br>
after this,use the code below to install wps for linux.<br>
<code>
rpm -ivh file.rpm (eg.rpm -ivh wps-office-10.1.0.5707-1.a21.x86_64.rpm)<br>
</code>
### problem:wpp may not use for centos 7<br>
<code>
error:./wpp: error while loading shared libraries: libbz2.so.1.0: cannot open shared object file: No such file or directory
</code><br>
solution:While ‘libbz2.so.1.0’ is not there, ‘libbz2.so.1’ is there and it is very likely it works well as for ‘libbz2.so.1.0’. We can make a symbolic link to pretend there is a ‘libbz2.so.1.0’. <br>
<code>
ln -s /lib64/libbz2.so.1 /lib64/libbz2.so.1.0<br>
</code>