**ParaConverter** (developed in collaboration with [CINECA](http://www.cineca.it/) within the [HBP](https://www.humanbrainproject.eu/) project) is a **python** script that launches multiple instances of [TeraConverter](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/TeraConverter) on a different portion of the dataset, ideally reaching perfect speedups (n CPUs = nx faster) of the conversion process if the I/O subsystem provides enough parallelism in both secondary storage access and data transfer.
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> this version is no longer maintained. We have developed a new tool, named ParaConverter 2, that greatly outperforms ParaConverter. If you are interested, please contact the developers.<br><br>
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> see the [Limitations](https://github.com/abria/TeraStitcher/wiki/ParaConverter#limitations) section for more details.<br><br>

## Prerequisites
1. Python 2.6, 2.7, 3.2 or above. We suggest Python 2.7.12 ([download](https://www.python.org/downloads/release/python-2712/)).

2. a working MPI implementation. [MPICH](https://www.mpich.org/) and [Open-MPI](https://www.open-mpi.org/) are two valid options. We suggest Open-MPI v1.10 ([download](https://www.open-mpi.org/software/ompi/v1.10/) and [installation instructions](https://wiki.helsinki.fi/display/HUGG/Open+MPI+install+on+Mac+OS+X)). To check that your MPI works and which implementation is running, just type `mpirun --version` or `mpiexec --version`. You should also check that you have a working `mpicc` compiler: just type `mpicc` and check if it can execute. <br>
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> If you are using CentOS or RedHat, there is a [known bug](https://bugzilla.redhat.com/show_bug.cgi?id=1148992) in the preinstalled `mpich` which may conflict with the requirement #3. Please remove any existing MPI installation (e.g. `yum remove mpich*`) and then install `openmpi` with `yum install mpi4py-openmpi`. To enable `openmpi`, run `module load openmpi-x86_64` or `module load mpi/openmpi-x86_64` (if you don't have the `module` utility, install it with `yum install environment-modules`). <br>

3. MPI for Python (`mpi4py`, [installation instructions](https://mpi4py.readthedocs.io/en/stable/install.html))

4. a working TeraConverter executable ([download](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/TeraConverter#download)) in the system `PATH` (i.e. you must be able to call `teraconverter` from command-line from any place)<br><br>

## Download
Download [`paraconverter.py`](https://www.dropbox.com/s/h5oqeihwg1fqvph/paraconverter.py?dl=1).<br><br>
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> this version is no longer maintained. We have developed a new tool, named ParaConverter 2, that greatly outperforms ParaConverter. If you are interested, please contact the developers.<br><br>

## Usage
**`mpirun`** **`-np`** `<number of processes+1>` **`python`** `<paraconverter.py path>` `<teraconverter options>`
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> the number of processes must be increased by 1 because the approach is master/slave and one `mpi` process must be dedicated to act as a master.

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20">you need writing permissions on the path where you launch the mpirun command.

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> any TeraConverter option can be provided (see [Usage](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/TeraConverter#usage)) except the data [subset selection](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/TeraConverter#--h0integer---h1---v0---v1---d0---d1) options.<br><br>

## Demo
* download and unpack the example dataset at [this link](https://drive.google.com/file/d/0Bw_NEuFt5pE6QTNkQ1phSmExaG8/view?usp=sharing)
* follow the [demo of TeraConverter](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/TeraConverter) to see how long it takes to convert the example image with one instance of TeraConverter
* follow the demo below and in your case choose the appropriate number of processes depending on your CPUs<br><br>
<a href="http://www.youtube.com/watch?feature=player_embedded&v=VbnANYGe7oU
" target="_blank"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/paraconverter.demo.png" 
alt="Click to play" width="100%" border="10" /></a>

In this demo, we obtain a _speedup_ of 1.4x and an _efficiency_ of about 70% with 2 instances of TeraConverter running on a MacBook Pro with a dual-core CPU and input/output from/to the local SSD storage.<br>
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> the _efficiency_ is calculated as the ratio between _speedup_ and _degree of parallelism_, so in our case it is 1.4/2 = 0.7, or 70%. For more details about the highest achievable speedup and efficiency, see the next section. 
<br><br>

## Limitations
Conversion of large 3D images is an **I/O bound** operation. Although some computation might be needed (e.g. for compression/decompression), the whole dataset to be converted has to be first _read_ from the original format and then _written_ to the final format.

That said, in order to achieve **high speedups** with ParaConverter, one has to consider the following **limitations**:
* **the number of physical CPU cores available**: the `-np` option _should not_ set a number of processes higher than the available physical CPU cores. Thus, with a quad-core CPU, the highest (ideal) achievable speedup is 4x, and so on.
* **the underlying I/O system**: it is highly desirable to have an I/O subsystem supporting **parallel I/O**, i.e. an hardware I/O architecture that can execute multiple physical accesses to secondary storage and related data transfers in parallel. If I/O is not really parallelised, for the [Amdahl law](http://home.wlu.edu/~whaleyt/classes/parallel/topics/amdahl.html), the achievable speedup is necessarily limited.  
* **the file format**: it is highly desirable to have a file format (both in input and in output) allowing to access only a portion of the dataset in a single I/O operation so that when multiple I/O operations are issued in parallel the same data are not accessed and transferred twice. Among the [file formats](https://github.com/Vaa3D/Vaa3D_Wiki/wiki/TeraConverter#supported-file-formats) supported by TeraConverter, tiled formats (both TIFF and Vaa3D), all Vaa3D formats, and HDF5 formats do meet this requirement.

An important observation is that the achieved speedups should be evaluated taking into account the performance of the I/O subsystem. In other words it may be trivial achieve high speedups when the I/O subsystem supports transparently parallel I/O operations, while it could be considered a remarkable result to achieve even limited speedups thanks to a careful management of all other resources involved in the conversion on systems that do not support parallel I/O or support it at a limited extent.<br><br>

## Credits
* Massimiliano Guarrasi ([m.guarrasi@cineca.it](mailto:m.guarrasi@cineca.it)), CINECA (Bologna, Italy) 
* Giulio Iannello ([g.iannello@unicampus.it](mailto:g.iannello@unicampus.it)), Full Professor and Dean of the Department of Engineering, University Campus Bio-Medico of Rome (Rome, Italy)
* Alessandro Bria ([a.bria@unicas.it](mailto:a.bria@unicas.it)), Post-doc, University of Cassino and L. M. (Cassino, Italy)
* Hanchuan Peng ([hanchuanp@alleninstitute.org](mailto:hanchuanp@alleninstitute.org)), Associate Investigator, Allen Institute for Brain Science