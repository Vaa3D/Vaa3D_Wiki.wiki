# Check out location
```
	svn co https://svn.janelia.org/penglab/projects/vaa3d_tools/released_plugins/v3d_plugins/recenterimage
```

# Usage

## menu
  * ReCenterImage
  * About

## func
  * iRecenter
  * help

```
   Usage: v3d -x recenterimage -f iRecenter -i <input_image> -o <output_image> -p 
                #s <save_blending_result zero(false)/nonzero(true)> #x <dimx> #y <dimy> #z <dimz>

   e.g. v3d -x recenterimage -f iRecenter -i input.raw -o output.raw -p 0 64 64 64
```