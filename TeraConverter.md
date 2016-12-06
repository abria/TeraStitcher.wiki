TeraConverter is a command-line tool for **converting** terabytes (and more) of multidimensional (3/4/5D) image data from/to different formats. Specifically, it can:
* **convert** one format (e.g. TIFF series) to another (e.g. Imaris HDF5)
* generate a **multiresolution pyramid** suited for **real-time visualization** with [TeraFly](https://github.com/abria/TeraStitcher/wiki/TeraFly) and [BigDataViewer](http://imagej.net/BigDataViewer) 
* **stitch** multiple image stacks given their positions (this replaces the [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step of [TeraStitcher](https://github.com/abria/TeraStitcher/wiki))
* perform _any_ of the previous tasks on a _x_-_y_-_z_ **subset** of the input data, with one or multiple CPUs (for more details about **parallel execution**, see [ParaConverter](https://github.com/abria/TeraStitcher/wiki/ParaConverter))

<style>
table:nth-of-type(1) {
    display:table;
    width:100%;
}
table:nth-of-type(1) th:nth-of-type(2) {
    width:10%;
}
</style>
### Download
* you can build it [from source](https://github.com/abria/TeraStitcher/wiki/Get-and-build-source-code) along with TeraStitcher by enabling `WITH_UTILITY_MODULE_teraconverter` at CMake time.
* you can download the latest pre-built binaries for [Windows](https://www.dropbox.com/s/77bzmyhw5uvrcb3/teraconverter.exe?dl=1), [Linux](https://www.dropbox.com/s/xjsjvwz5tpqic61/teraconverter?dl=1), or [MacOS](https://www.dropbox.com/s/07ujqsrw148ksp6/teraconverter?dl=1). No external dependencies required.

### File formats supported
File format | Description | Support                                
---| ---- | ---
**`TIFF (3D)`** | a multipage 3D TIFF file (grayscale or RGB) | input
**`TIFF (series, 2D)`** | a folder containing a series (1+) of 2D TIFF files (grayscale or RGB) | input, output
**`TIFF (tiled, 2D)`** | _y_-_x_-_z_ hierarchy of tiles with each tile composed by a series of 2D TIFF files (grayscale or RGB) | input
**`TIFF (tiled, 3D)`** | _y_-_x_-_z_ hierarchy of tiles with each tile composed by a series of multipage 3D TIFF files (grayscale or RGB)| input

* **`TIFF (3D)`**: a multipage 3D TIFF file (grayscale or RGB)
* **`TIFF (series, 2D)`**: a folder containing a series (1+) of 2D TIFF files (grayscale or RGB)
* **`TIFF (tiled, 2D)`**: _y_-_x_-_z_ hierarchy of tiles with each tile composed by a series of 2D TIFF files (grayscale or RGB)
* **`TIFF (tiled, 3D)`**: _y_-_x_-_z_ hierarchy of tiles with each tile composed by a series of multipage 3D TIFF files (grayscale or RGB)
* **`TIFF (tiled, 4D)`**: _c_-_y_-_x_-_z_ hierarchy of tiles with each tile composed by a series of multipage 3D TIFF files (grayscale only)
* **`Vaa3D raw`**: a 3D [Vaa3D](www.vaa3d.org) raw file (grayscale or RGB)
* **`Vaa3D raw (series, 2D)`**: a folder containing a series (1+) of 2D TIFF files (grayscale or RGB)
* **`Vaa3D raw (tiled, 2D)`**: _y_-_x_-_z_ hierarchy of tiles with each tile composed by a series of 2D Vaa3D raw files (grayscale or RGB)
* **`Vaa3D raw (tiled, 3D)`**: _y_-_x_-_z_ hierarchy of tiles with each tile composed by a series of 3D Vaa3D raw files (grayscale or RGB)
* **`Vaa3D raw (tiled, 4D)`**: _c_-_y_-_x_-_z_ hierarchy of tiles with each tile composed by a series of 3D Vaa3D raw files (grayscale only)


<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/tiled.fileformat.png">