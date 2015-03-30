# Check out location
```
	svn co https://svn.janelia.org/penglab/projects/vaa3d_tools/released_plugins/v3d_plugins/resample_swc
```

# Usage

## menu
  * resample
  * about

## func
  * resample\_swc
  * help

```
   Usage : v3d -x resample_swc -f resample_swc -i <inswc_file> -o <outswc_file> -p <step>

    -i <input_file_name>:   input .swc
    -o <output_file_name>:  (not required) resampled swc file. DEFAULT: 'inputName_resampled.swc'
    -p <step_length>:       step length for resampling.

    Demo: v3d -x resample_swc -f resample_swc -i test.swc -o test_resampled.swc -p 1
```