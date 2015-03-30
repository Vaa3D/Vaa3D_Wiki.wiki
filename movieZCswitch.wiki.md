# Check out location
```
	svn co https://svn.janelia.org/penglab/projects/vaa3d_tools/released_plugins/v3d_plugins/5dstackconverter
```

# Usage

## menu
  * 5D Stack Converter
  * about this plugin

## func
  * 5dconvt
  * help
```
   Usage : v3d -x movieZC -f 5dconvt -i <inimg_file> -o <outimg_file> -p <mode> <timepoints>

       mode  1: convert from 5d to 4d, 2: convert from 4d to 5d, default 2 
       timepoints   number of time points, default 1

   e.g. v3d -x movieZC -f 5dconvt -i input.raw -o output.raw -p 2 1

```