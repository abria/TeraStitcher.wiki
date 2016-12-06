**ParaConverter** is a **python** script that launches multiple instances of [TeraConverter](https://github.com/abria/TeraStitcher/wiki/TeraConverter) on a different portion of the dataset, ideally reaching perfect speedups (n CPUs = nx faster) of the conversion process if the I/O subsystem provides enough parallelism in both secondary storage access and data transfer.
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> see the [Limitations](https://github.com/abria/TeraStitcher/wiki/ParaConverter#limitations) section for more details.

### Prerequisites
* a working MPI implementation. We suggest Open-MPI v1.10 ([download](https://www.open-mpi.org/software/ompi/v1.10/) and [installation instructions](https://wiki.helsinki.fi/display/HUGG/Open+MPI+install+on+Mac+OS+X)).
* Python 2.6, 2.7, 3.2 or above. We suggest Python 2.7.12 ([download](https://www.python.org/downloads/release/python-2712/)).
* MPI for Python (`mpi4py`, [installation instructions](https://mpi4py.readthedocs.io/en/stable/install.html))
* a working TeraConverter executable ([download](https://github.com/abria/TeraStitcher/wiki/TeraConverter#download))

### Download
Download `paraconverter.py` [here](https://www.dropbox.com/s/h5oqeihwg1fqvph/paraconverter.py?dl=0) and put it in the same folder of the `teraconverter` executable.

### Usage
todo

### Limitations
todo

### Credits
todo