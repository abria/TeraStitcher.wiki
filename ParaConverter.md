**ParaConverter** is a **python** script that launches multiple instances of [TeraConverter](https://github.com/abria/TeraStitcher/wiki/TeraConverter) on a different portion of the dataset, ideally reaching perfect speedups (n CPUs = nx faster) of the conversion process if the I/O subsystem provides enough parallelism in both secondary storage access and data transfer.
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> see the [Limitations](https://github.com/abria/TeraStitcher/wiki/ParaConverter#limitations) section for more details.

### Prerequisites
* a working MPI implementation. We suggest Open-MPI v1.10 ([download](https://www.open-mpi.org/software/ompi/v1.10/) and [installation instructions](https://wiki.helsinki.fi/display/HUGG/Open+MPI+install+on+Mac+OS+X)).
* Python 2.6, 2.7, 3.2 or above. We suggest Python 2.7.12 ([download](https://www.python.org/downloads/release/python-2712/)).
* MPI for Python (`mpi4py`, [installation instructions](https://mpi4py.readthedocs.io/en/stable/install.html))
* a working TeraConverter executable ([download](https://github.com/abria/TeraStitcher/wiki/TeraConverter#download)) in the system `PATH` (i.e. you must be able to call `teraconverter` from command-line from any place)

### Download
Download [`paraconverter.py`](https://www.dropbox.com/s/h5oqeihwg1fqvph/paraconverter.py?dl=1).

### Usage
**`mpirun`** **`-np`** `<number of processes+1>` **`python`** `<paraconverter.py path>` `<teraconverter options>`
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> the number of processes must be increased by 1 because the approach is master/slave and one `mpi` process must be dedicated to act as a master.

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> any TeraConverter option can be provided (see [Usage](https://github.com/abria/TeraStitcher/wiki/TeraConverter#usage)) except the data [subset selection](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--h0integer---h1---v0---v1---d0---d1) options.

### Demo
* download and unpack the example dataset from [this link]()
* todo

### Limitations
todo

### Credits
* Massimiliano Guarrasi ([m.guarrasi@cineca.it](mailto:m.guarrasi@cineca.it)), CINECA (Bologna, Italy) 
* Giulio Iannello ([g.iannello@unicampus.it](mailto:g.iannello@unicampus.it)), Full Professor and Dean of the Department of Engineering, University Campus Bio-Medico of Rome (Rome, Italy)
* Alessandro Bria ([a.bria@unicas.it](mailto:a.bria@unicas.it)), Post-doc, University of Cassino and L. M. (Cassino, Italy)