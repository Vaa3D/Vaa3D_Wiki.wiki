# Installation and environment setup
_TeraVR_ is released Open Source, as part of Vaa3D (https://github.com/Vaa3D/release). References and protocols for installing and using Vaa3D can be found at (Peng, H., Bria, A., Zhou, Z., Iannello, G., & Long, F. (2014). Extensible visualization and analysis for multidimensional images using Vaa3D. _Nature Protocols_, 9(1), 193–208.). While Vaa3D can be used directly on a common workstation or laptop, using TeraVR requires a virtual reality environment to be properly deployed. Currently, TeraVR is compatible with off-the-shelf VR equipment such as HTC Vive and Vive Pro. The user can go to https://www.vive.com/setup/ to download the software for Vive and follow the on-screen instructions to install it (**Figure 1**). During installation, the user will also be guided to set up the lighthouses, connect the headset to the computer or laptop, pair the Vive controllers, and initialize the virtual environment. A detailed instruction on Vive installation can be found at https://support.steampowered.com/steamvr/HTC_Vive/ .
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/runHTC.png)

**Figure 1**. Installation of the Vive software.

Sometimes, there might be needs for deploying multiple TeraVR systems in a same workspace. In that case, each computer running TeraVR needs to be independently equipped with a Vive headset and two Vive controllers. However, they can conveniently share a same pair of lighthouses for movement tracking (**Figure 2**).






# Overview
The Vaa3D-VR system is based on an extension of the virtual reality environment on the Vaa3D platform. 
You can perform various operations on neurons in virtual reality, just like in 2D, and more realistic.
Vaa3D-VR Currently only supports HTC Vive

# Setup Vaa3D
If you have not installed Vaa3D,
You can go to [here](http://vaa3d.org) download the latest version
If you have any problems during the installation of Vaa3D,You can go to  [here](https://github.com/Vaa3D/Vaa3D_Wiki/wiki) for guidance.
# Setup of VR environment
For users who are using HTC Vive for the first time, follow the steps below to configure the VR environment.
## 1.Download HTC Vive
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/dowloadHTC.png)

Download the HTC Vive software at [here](www.htcvive.com/setup)
## 2.Run HTC Vive
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/runHTC.png)
The software will guide you through the installation process.
Don't forget to install Steam VR, its installation process is very simple, you just need to follow the guidance to finish the initialization settings.
## 3.configuration of HTC Vive device
[Youtube tutorial](https://www.youtube.com/playlist?list=PL1JC6N9u4ERhkptbbnXDvRk2XTqD_i-N9)

[Text tutorial](https://support.steampowered.com/steamvr/HTC_Vive)
# Using Vaa3D VR
## Run Steam VR
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/runSteamVR.png)

Run SteamVR and make sure all the green lights on the panel have been lit up.

## Enter Vaa3D VR
Run Vaa3D.exe
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/%E6%8D%95%E8%8E%B7.PNG)

Enter the function shown in the above,then you can see "see in VR" in the function panel.
Now you can enjoy the operation of neurons in virtual reality.
## LeftController(without ball)
![LeftController(without ball)](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/newLeftcontroller.png) 

Grip:You can switch the controller mode with the grip

TouchPad:Used to control the current mode

DisplayPanel:used to show what mode is currently in

Trigger：Press the trigger to bind the neuron and controller. This function allows neurons to move along with your left controller. If you are too far away from the neuron or want to look at it from a different angle of view, you can try this function.

### Mode 1:Terafly Shift
When you want to observe the neurons in the adjacent area under the current resolution, then you can press OK, and the view of the neuron extends to the direction of the controller.(press OK)
### Mode 2:Terafly Zoom
Zoom in:You will enter the next level of resolution with the controller as the center,that means You can see more details of the neuron.(press OK)
Zoom out:Return to the upper level resolution
### Mode 3:Contrast 
When the neuron signal is too weak,you can try to increase the contrast(press +).This will make your image very bright, so please do not keep the image in high contrast for your eyes :)
When you think the contrast is too high, you can reduce the contrast（press -).
### Mode 4: Undo/Redo
Undo:Revoke last operation.(only 5 operations can be revoked at most)（press left side of TouchPad)
Redo: Redo last operation （press right side of TouchPad)
### Mode 6:Change Color
it can change color of lines and colors you draw after.You'll be able to customize Axons and dendrites color exactly to your liking.
### Mode 5:Surface Mode
When you follow a complex neuron, there may be a lot of lines around you, which may affect your observation of the current neurons, and you can use this function to hide the lines that were painted before.
### Mode 6:Virtual Finger
In this mode, the neuron tracking line will automatically attach to the nearest neuron.But sometimes it can go wrong too, so you can turn this function off when you want to track the neurons completely along the controller.
### Mode 7:Freeze View 
Just like it writes, this function will lock your perspective.when you want to share your current view with others,you can turn it on,then you can hand over the helmet to others.
### Mode 8:Line Width
According to +/ in the panel 1,you can change your tracing line width.(PS:There are 9 levels of line width in total)
### Mode 9:Auto Rotation
You can turn on this function if you need neurons to rotate automatically.
## RightController(with ball)
![RightController(with ball)](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/newrightcontroller.png)

Like the left handle, the Switch button is used to switch functions.The difference is the TouchPad, which is used to move and rotate neurons.You can press the left or right side of the TouchPad to switch the mobile mode.
### Mode 1 in TouchPad
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/P1mode1.png) 

You can move neurons along the direction of the controller by put your finger on TouchPad without pressing.
### Mode 2 in TouchPad
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/P1mode2.png)

Similiar to Mode 1,you can rotate the neuron with the function.
### Mode 3  in TouchPad
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/P1mode3.png)

It will stretch your neuron image along the Z axis (up to five times).
### Mode 1 in DisplayPanel
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/p2mode1.png)

Create a maker at the front of the controller.Makers are usually used to mark different branches or cell body.(with different color)
### Mode 2 in DisplayPanel
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/p2mode2.png)

Delete the maker generated by mode 1
### Mode 3 in DisplayPanel
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/p2mode3.png)

A powerful function, it can generate lines along controller, The lines can automatically track nearby neuronsMode (if Virtual Finger is on)
### Mode 4 in DisplayPanel
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/p2mode4.png)

Delete trackling line by putting the controller on the line generated by a mode 4
### Mode 5 in DisplayPanel
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/p2mode5.png)

If you have some deviation in the line, Press and hold the trigger near the node you want to edit, drag the corresponding node to the current position of the controller, and release the trigger to update the node position.
### Mode 6 in DisplayPanel
![](https://github.com/Ritchielambda/Vaa3D_Wiki/blob/master/p2mode6.png)

When you only want to delete a part of a line, you can use this function to split it first and then delete it.(press trigger near the node you want to split,if line is too short,it can't be split)
# Troubleshooting

## 1. After launching VR mode, there is no signal in the HMD except for the default background.
