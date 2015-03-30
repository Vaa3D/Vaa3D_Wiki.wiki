# Check out location
```
	svn co https://svn.janelia.org/penglab/projects/vaa3d_tools/released_plugins/v3d_plugins/edge_of_maskimg
```

# Usage

## menu
  * Label edge of a mask image using the original label values
  * Label edge of a mask image using intensity 255
  * about this plugin

## func
  * masking
  * help
```
   Usage : v3d -x masking -f masking -i <inimg_file> -o <outimg_file> -p <method_code>

      method_code  0: Label edge of a mask image using the original label values, 
                   1: Label edge of a mask image using intensity 255

   e.g. v3d -x masking -f masking -i input.raw -o output.raw -p 0
```