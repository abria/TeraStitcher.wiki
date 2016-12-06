TeraConverter is a command-line tool for **converting** terabytes (and more) of multidimensional (3/4/5D) image data from/to different formats. Specifically, it can:
* **convert** one format (e.g. TIFF series) to another (e.g. Imaris HDF5)
* generate a **multiresolution pyramid** suited for **real-time visualization** with [TeraFly](https://github.com/abria/TeraStitcher/wiki/TeraFly) or for [BigDataViewer](http://imagej.net/BigDataViewer) 
* **stitch** multiple image stacks given their positions (this replaces the [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step of [TeraStitcher](https://github.com/abria/TeraStitcher/wiki))

### Download
* you can build it [from source](https://github.com/abria/TeraStitcher/wiki/Get-and-build-source-code) along with TeraStitcher by enabling `WITH_UTILITY_MODULE_teraconverter` at CMake time.
* you can download the latest pre-built binaries for [Windows](https://www.dropbox.com/s/77bzmyhw5uvrcb3/teraconverter.exe?dl=1), [Linux](https://www.dropbox.com/s/xjsjvwz5tpqic61/teraconverter?dl=1), or [MacOS](https://www.dropbox.com/s/07ujqsrw148ksp6/teraconverter?dl=1). No external dependencies required.

### File formats supported
* `TIFF (3D)`: a multi-page TIFF file containing a 3D image (grayscale or RGB)
* `TIFF (series, 2D)`: a folder containing a series (1+) of 2D TIFF files (grayscale or RGB)
* `TIFF (tiled, 2D)`: three-leveled _y_-_x_-_z_ hierarchy of tiles (see image below, only _y_,_x_,_z_ columns) with each tile composed by a series of 2D TIFF files


<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/tiled.fileformat.png">