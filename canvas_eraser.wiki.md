# Check out location
```
	svn co https://svn.janelia.org/penglab/projects/vaa3d_tools/released_plugins/v3d_plugins/canvas_eraser
```

# Usage

## menu
  * Change canvas size and fill all 0 values
  * Change canvas size and fill a specific value
  * about this plugin

## func
  * cae
  * help

```
   Usage : v3d -x eraser -f cae -i <inimg_file> -o <outimg_file> -p <xdim> <ydim> <zdim> <vv>

     xdim       new x dimension size, default 128,
     ydim       new y dimension size, default 128,
     zdim       new z dimension size, default 64,
     vv         voxel value to be filled, default 0

   e.g. v3d -x eraser -f cae -i input.raw -o output.raw -p 128 128 64 0

```