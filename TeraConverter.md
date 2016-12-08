TeraConverter is a command-line tool for **converting** terabytes (and more) of multidimensional (3/4/5D) image data from/to different formats. Specifically, it can:
* **convert** one format (e.g. TIFF series) to another (e.g. Imaris HDF5)
* generate a **multiresolution pyramid** suited for **real-time visualization** with [TeraFly](https://github.com/abria/TeraStitcher/wiki/TeraFly) and [BigDataViewer](http://imagej.net/BigDataViewer) 
* **stitch** multiple image stacks given their positions (this replaces the [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step of [TeraStitcher](https://github.com/abria/TeraStitcher/wiki))
* perform _any_ of the previous tasks on a _x_-_y_-_z_ **subset** of the input data, with one or multiple CPUs (for more details about **parallel execution**, see [ParaConverter](https://github.com/abria/TeraStitcher/wiki/ParaConverter))
<br><br>

## Quick navigation
<a href="https://github.com/abria/TeraStitcher/wiki/TeraConverter#download"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon_setup.png"  width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/TeraConverter#download">Download and install</a>
------------- | -------------
<a href="https://github.com/abria/TeraStitcher/wiki/TeraConverter#supported-file-formats"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon-format.png"  width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/TeraConverter#supported-file-formats">**Supported file formats**</a>
<a href="https://github.com/abria/TeraStitcher/wiki/TeraConverter#usage"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon_help.png"  width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/TeraConverter#usage">**Usage**</a>
<a href="https://github.com/abria/TeraStitcher/wiki/TeraConverter#usage"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon_idea.png"  width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/TeraConverter#demo">**Demo**</a>
<a href="https://github.com/abria/TeraStitcher/wiki/TeraConverter#usage"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon-demo.png"  width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/TeraConverter#memory-requirements">**Memory requirements**</a>
<br><br>

## Download
Platform | O.S.| File                                 
------------- | ------------- | ------------- 
`x64`| `Windows 7`+ | [teraconverter.exe](https://www.dropbox.com/s/77bzmyhw5uvrcb3/teraconverter.exe?dl=1)
`x86_64`| `Linux Redhat`/`Fedora`/`Ubuntu`/`CentOS` | [teraconverter](https://www.dropbox.com/s/xjsjvwz5tpqic61/teraconverter?dl=1)
`x86_64`| `MacOS X 10.6`+| [teraconverter](https://www.dropbox.com/s/07ujqsrw148ksp6/teraconverter?dl=1)

Alternatively, you can build TeraConverter [from source](https://github.com/abria/TeraStitcher/wiki/Get-and-build-source-code) along with TeraStitcher by enabling `WITH_UTILITY_MODULE_teraconverter` at CMake time.
<br><br>

## Supported file formats
* **`TIFF (3D)`** [_input_]<br>
a multipage 3D TIFF file (grayscale or RGB)
* **`TIFF (series, 2D)`** [_input_/_output_]<br>
a folder containing a series (1+) of 2D TIFF files (grayscale or RGB)
* **`TIFF (tiled, 2D)`** [_input_/_output_]<br>
_y_-_x_-_z_ hierarchy of tiles, each tile is a series of 2D TIFF files (grayscale or RGB)
* **`TIFF (tiled, 3D)`** [_input_/_output_]<br>
_y_-_x_-_z_ hierarchy of tiles, each tile is a series of multipage 3D TIFF files (grayscale or RGB)
* **`TIFF (tiled, 4D)`** [_input_/_output_]<br>
_c_-_y_-_x_-_z_ hierarchy of tiles, each tile is a series of multipage 3D TIFF files (grayscale only)
* **`Vaa3D raw`** [_input_]<br>
a 3D [Vaa3D](www.vaa3d.org) raw file (grayscale or RGB)
* **`Vaa3D raw (series, 2D)`** [_input_/_output_]<br>
a folder containing a series (1+) of 2D TIFF files (grayscale or RGB)
* **`Vaa3D raw (tiled, 2D)`** [_input_/_output_]<br>
_y_-_x_-_z_ hierarchy of tiles, each tile is a series of 2D Vaa3D raw files (grayscale or RGB)
* **`Vaa3D raw (tiled, 3D)`** [_input_/_output_]<br>
_y_-_x_-_z_ hierarchy of tiles, each tile is a series of 3D Vaa3D raw files (grayscale or RGB)
* **`Vaa3D raw (tiled, 4D)`** [_input_/_output_]<br>
_c_-_y_-_x_-_z_ hierarchy of tiles, each tile is a series of 3D Vaa3D raw files (grayscale only)
* **`HDF5 (BigDataViewer)`** [_input_/_output_]<br>
a HDF5 file containing a [BigDataViewer](http://imagej.net/BigDataViewer) 3D image (grayscale or RGB)
* **`HDF5 (Imaris IMS)`** [_input_/_output_]<br>
a HDF5 file containing a [Imaris](http://www.bitplane.com/imaris/imaris) 3D image (grayscale or RGB)
* **`TIFF (unstitched, 3D)`** [_input_]<br>
a [TeraStitcher XML descriptor](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#xml-descriptors) pointing to a valid **unstitched image**

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> all the previous formats can be extended to a **fifth dimension** (time _t_) either by having one separated file (or folder) for each time point (TIFF and Vaa3D formats), or by storing all time points into one file (HDF5 formats).

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> all the previous formats, can be extended to a **sixth dimension** (pyramid resolution layer `l`) either by having separated folders (TIFF and Vaa3D formats), or by storing all image resolutions into one file (HDF5 formats).

The image below depicts the **general schema** of the 3D (_y_-_x_-_z_) tiled formats (TIFF and Vaa3D), with the optional _c_ (channel), _t_ (time) and _l_ (pyramid resolution layer) dimensions. The `u` is the space unit (e.g. 1 micrometer).
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/tiled.fileformat.png">
<br><br>

## Usage
TeraConverter is a **command line tool**. A user-friendly GUI version including most (but not all) the functionalities of the command-line version is available within [Vaa3D](www.vaa3d.org) under `Vaa3D Menu > Advanced > Big-Image-Data > TeraConverter`. Here, we describe the basic usage options of the command-line version only. For advanced options, type `teraconverter --help`.

`teraconverter -s=<source> -d=<destination>` [`--sfmt`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--sfmtstring) [`--dfmt`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--dfmtstring) [[`--resolutions`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--resolutionsstring)] [[`--width`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--widthinteger---height---depth)] [[`--height`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--widthinteger---height---depth)] [[`--depth`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--widthinteger---height---depth)] [[`--H0`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--h0integer---h1---v0---v1---d0---d1)] [[`--H1`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--h0integer---h1---v0---v1---d0---d1)] [[`--V0`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--h0integer---h1---v0---v1---d0---d1)] [[`--V1`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--h0integer---h1---v0---v1---d0---d1)] [[`--D0`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--h0integer---h1---v0---v1---d0---d1)] [[`--D1`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--h0integer---h1---v0---v1---d0---d1)] [[`--parallel`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--parallel)]



___
##### `--sfmt=<string>`
Any of the supported _input_ formats listed in the [Supported file formats](https://github.com/abria/TeraStitcher/wiki/TeraConverter#supported-file-formats) section. 

___
##### `--dfmt=<string>`
Any of the supported _output_ formats listed in the [Supported file formats](https://github.com/abria/TeraStitcher/wiki/TeraConverter#supported-file-formats) section.

___
##### `--resolutions=<string>`
Resolutions indices ( layers `l`) of the image pyramid to be produced. `l` must be in [0,10] and `2^l` is the corresponding subsampling factor. Default is `0`, that means that only the original resolution (subsampling factor `2^0=1`) will be produced. For instance: `0123` means pyramid layers 0, 1, 2 and 3 will be produced; `25` means pyramid layers 2 and 5 will be produced; and so on.

___
##### `--width=<integer>`, `--height`, `--depth`
Tiles dimension along _x_, _y_ and _z_, respectively (for _tiled output_ formats, only).

___
##### `--H0=<integer>`, `--H1`, `--V0`, `--V1`, `--D0`, `--D1`
[`H0`,`H1`) `x` [`V0`,`V1`) `x` [`D0`,`D1`) define the _x_-_y_-_z_ subset of the input data to process.

___
##### `--parallel`
Allows parallel execution of multiple instances of TeraConverter.
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> activating this flag does not mean that multiple parallel instances will be launched automatically. Instead, this flag **must** be activated when multiple instances of TeraConverter are launched in parallel on the same input (partitioned into _n_ subsets for _n_ CPUs) and output. To fully automatize this process, see [ParaConverter](https://github.com/abria/TeraStitcher/wiki/ParaConverter).
<br><br>

## Demo
Download and unpack the example dataset at [this link](https://drive.google.com/file/d/0Bw_NEuFt5pE6QTNkQ1phSmExaG8/view?usp=sharing) and follow the demo below.<br><br>
<a href="http://www.youtube.com/watch?feature=player_embedded&v=W_kS092Eaoc
" target="_blank"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/teraconverter.demo.png" 
alt="Click to play" width="100%" border="10" /></a>
<br><br>

## Memory requirements
Let be
* `Dx` and `Dy` the _x_ and _y_ dimensions of the input image `I`
* `D` = max(`Dx`, `Dy`)
* `L` the higher resolution layer in [`--resolutions`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--resolutionsstring)
* `bx` = [`--width`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--widthinteger---height---depth)
* `by` = [`--height`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--widthinteger---height---depth)
* `B` the number of bytes per pixel (e.g. 1 for 8-bit, 2 for 16-bit)
* `C` the number of channels (e.g. 1 for grayscale, 3 for RGB)

Then the overall memory requirement for converting an input image `I` is governed by<br><br>
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/teraconverter.memory.png"> 