<font size='5'> <b>Content</b> </font>


# <font color='red'>Generate a list of default plugins when you build Vaa3D</font>

Under Mac or Linux, when you run the respective build.macx or build.linux scripts to build Vaa3D from source code (and assume you have checked out all source code and set up the symbolic links correctly - see explanation on [this page](Vaa3DPlugins.wiki)), you will have the "released" plugins shown in Table below.

## Find & Invoke Plugins
### <font color='blue'>How to find the list of plugins</font>

1. If you run command line, you can type the command
```
vaa3d -h
```
(or a similar way to launch the executable, -- depending on your OS) to print all available modules/plugins.

2. If you use Vaa3D GUI, you can go to main menu -> Plug-In -> Plug-in Manager.

### <font color='blue'>How to run a particular plugin and its modules </font>

1. If you run command line, you can type the command
```
vaa3d -h -x <unique_sub_string_of_the_plugin_dynamic_library_file>
```
to get the available do\_menu and do\_func lists for this plugin. Then you can directly invoke particular plugin menu or func by using the command
```
vaa3d -x <unique_sub_string_of_the_plugin_dynamic_library_file> -m <menu_name>
vaa3d -x <unique_sub_string_of_the_plugin_dynamic_library_file> -f <func_name> -i <input image> -o <output> -p <parameter list> -pf <parameter_file>
```

2. If you use Vaa3D GUI, you can go to main menu -> Plug-In and then select any plugin menu you want to run.

## How to compile/build a plugin
<font color='red'>The instructions for compiling plugins and running them on Vaa3D platform can be found <a href='CompilePlugins.wiki'>here</a>.</font>

# <font color='red'>Default Plugins</font>

| **Plugin Name** | **Description** | **Developer** |
|:----------------|:----------------|:--------------|
|[Vaa3D plugin creator](plugin_creator.wiki)|A plugin for creating standardized plugin projects|Hang Xiao      |
|[atlasguided seganno](atlasguided_stranno_partial.wiki)|Atlas-guided recognition and segmentation of cells|Lei Qu, Hanchuan Peng|
|[celegans straighten](celegans_straighten.wiki)|C. elegans straighten|Lei Qu, Hanchuan Peng|
|[bioimageIO Bioformat](imageIO_Bioformat.wiki)|Simple image reading using Bioformats library|Yang Yu, Yinan Wan, Hanchuan Peng|
|[5D stack Converter](movieZCswitch.wiki)|5D stack converter|Yang Yu        |
|[datatype converter](datatypeconvert.wiki)| Datatype Converting plugin| Yang Yu       |
|[Convert Image to AtlasViewMode](convert_img_to_atlasview.wiki)|Extracts an image's channels and save each of them as a separate image file, and then generates a linker file to link all of them, so that one can use Vaa3D's AtlasViewer to blend/see the data in a more flexible way|Hanchuan Peng  |
|[blend multiscanstcks](blend_multiscanstacks.wiki)|Blend multiple image stacks with various number of color channels, which share a common color channel (reference).|Yang Yu, Hanchuan Peng|
|[edge of maskimg](edge_of_maskimg.wiki)|Label the edge of a mask image (label field image)'s edge using either the original label values or white (255)|Hanchuan Peng  |
|[Distance Transform](dt.wiki)|Image filter - distance transform|Fuhui Long, Hanchuan Peng|
|[Gaussian Filter](gaussianfilter.wiki)|Image filter - Gaussian filter|Yang Yu        |
|[Greyscale Distance Transform](gsdt.wiki)|Image filter - greyscale distance transform|Hang Xiao      |
|[minMaxfilter](minMaxfilter.wiki)|Image filter - min/Max filter| Yang Yu       |
|[montage image sections](montage_image_sections.wiki)|Produces a montage view of all z slices|Jinzhu Yang, Hanchuan Peng|
|[recenterimage](recenterimage.wiki)|Recenter an image| Yang Yu       |
|[Rotate Image](rotateimg90.wiki)|A demo plugin to rotate image in certain plane|Hanchuan Peng  |
|[ssd registration](plugin_PQ_imagereg.wiki)|Non-rigid image registration|Lei Qu         |
|[XYZ Resolution](example_reset_xyz_resolution.wiki)| Check and set image voxel xyz resolution --a plugin to show Vaa3D plugin capability|Hanchuan Peng  |
|[ROI Editor](roi_editor.wiki)|Edit Regions of Interests (ROIs) of the image of the current window|Jinzhu Yang    |
|[Label Image Objects](regiongrow.wiki)|Image segmentation - label image objects by region growing|Yang Yu        |
|[lobeseger](lobeseg.wiki)|segments the two optic lobes (OLs) and the center brain (CB) of  3D confocal images of fluit fly brains. It can also segment just one lobe andthe center brain with suitable parameters. | Hanchuan Peng, Hang Xiao|
|[ifusion](ifusion.wiki)|Image fusion     |Yang Yu        |
|[istitch](imageStitch.wiki)|Image Stiching   |Yang Yu        |
|[Map View](mapviewer.wiki)|Mapview version 0.1|Jinzhu Yang    |
|[Simple adaptive thresholding](ada_threshold.wiki)|Image thresholding - Simple adaptive thresholding: for each voxel, compute a threshold which is the average intensity of its neighboring voxels and then subtract the threshold from the current voxel's intensity value.|Jinzhu Yang, Hanchuan Peng|
|[Linker File Generator](linker_file_generator.wiki)|Generate an ano file for all image/object files (sec, apo, tif, lsm, v3draw) in the given directory|Lei Qu, Hanchuan Peng|
|[Simple Movie Maker](moviefrom3dviewer.wiki)|Simple Movie maker from 3D Viewer|Lei Qu         |
|[Enhanced SWC Format Converter](eswc_converter.wiki)|Convert between swc and eswc, check eswc correctness|Yinan Wan      |
|[Global Neuron Feature](global_neuron_feature.wiki)|Compute global features for a certain neuron|Yinan Wan      |
|[Resample SWC](resample_swc.wiki)|Resample neuron swc subject to a fixed step length|Yinan Wan      |
|[Sort SWC](sort_neuron_swc.wiki)|Reallocate id for the points in 1 neuron (.swc) or mutiple neurons (.ano). Set a new root and sort the SWC file into a new order, where the newly set root has the id of 1, and the parent's id is less than its child's.|Yinan Wan      |
|[SWC to Maskimage](swc_to_maskimage.wiki)|Convert a SWC file to a mask image, where the area of the swc tubes will have non-zero values, and other area will have 0s.|Jinzhu Yang    |
|[Canvas Eraser](canvas_eraser.wiki)|Canvas Eraser. An early version of plugin demo to show plugin capability|Hanchuan Peng  |
|[Change Single Pixel Value](updatepxlval.wiki)|Change the value of a single pixel in the image|Yang Yu        |
|[Principal Skeleton Detection](principalskeleton_detection.wiki)|Detecting the principal skeleton of an image object|Lei Qu         |
|[refextract](refExtract.wiki)|Reference extraction|Yang Yu        |
|[3D viewer data push and display](ex_push.wiki)|Push plugin      |Hanchuan peng, Zongcai Ruan|
|[Plugin Call Each Other](ex_call.wiki)|Vaa3D Plugin Interface Demo - an example plugin (ex\_matrix) called by another plugin (ex\_call)|Zongcai Ruan   |
|[Mouse Event Monitor](mouse_monitor.wiki)|Vaa3D Plugin Interface Demo - a demo plugin to monitor the mouse event|Hang Xiao      |
|[Multi Image Interface](newwindow.wiki)|Vaa3D Plugin Interface Demo - V3DPluginInterface demo|Zongcai Ruan   |
|[Single Image interface](extrafilters.wiki)|Vaa3D Plugin Interface Demo - V3DSingleImageInterface demo |Zongcai Ruan   |
