We have decoupled the volume format (i.e. how files are arranged on the disk) from the image file format (e.g. `.tif`, `.jpe`). Please refer to the [Built-in I/O plugins](https://github.com/abria/TeraStitcher/wiki/Built-in-Input%5COutput-plugins) section for the list of supported file formats.

Here we describe:
* a volume format that can be directly imported into TeraStitcher (i.e. [two-level hierarchy of folders](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#two-level-hierarchy-of-folders))
* what you need in all the other cases (i.e. an [xml volume descriptor](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#xml-descriptors))

### Two-level hierarchy of folders
You can [directly import](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import#import-from-two-level-hierarchy-of-folders) your volume into TeraStitcher if tiles are organized as follows:

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-tiled.png">

  | Description
------------- | -------------
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-R.png" width="180"> | Root directory containing all the acquisition’s folders and files.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-1.png"> | First  level in the folder hierarchy and named as `FFFFFF` (6 digits). It contains one row or one column of tiles which share the coordinate `FFFFFF` along the first axis of the used reference system.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-2.png"> | Second level in the folder hierarchy and named as `FFFFFF_SSSSSS` (6 + 6 digits). It may be empty (empty tile) or contain one stack of images which share the coordinates `FFFFFF` and `SSSSSS` along the first and second axes of the used reference system, respectively.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-F.png"> | Image file named as `ZZZZZZ` (6 digits) corresponding to the coordinate along the Z axis. Both 2D and 3D image files are supported. As to the specific image format (e.g. `.tif`, `.jpe`), please refer to the [Built-in I/O plugins](https://github.com/abria/TeraStitcher/wiki/Built-in-Input%5COutput-plugins) section.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-RS.png"> | Reference system used. In this example, the reference system is `(V,H,D)` (or, equivalently, `(Y,X,Z)`). More generally, it could be any combination of axes provided that the third axis is always `D` (or, equivalently, `Z`).

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> Coordinates `FFFFFF`, `SSSSSS` and `ZZZZZZ` are expressed in tenths of microns. However, you can use your own scale provided that you scale accordingly the [voxel size parameters](https://github.com/abria/TeraStitcher/wiki/Command-line-interface#--vxl1real).

<br>

### XML descriptors
TeraStitcher supports _any_ volume format consisting of a 2D matrix of tiles which divide the volume in the `XY` plane. Let us refer to it as the `TiledXY` volume format. Each tile can be composed either by a series of 2D image files (`TiledXY|2Dseries`) or by a series of 3D image files (`TiledXY|3Dseries`). 

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> **Starting from TeraStitcher v.1.9.x, no assumptions are made on how files are arranged on the disk. They could be stored either in separated folders or even all in the same folder**.


> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> 3D-tiling support (i.e. `TiledXYZ`) is in development (see [Developments](https://github.com/abria/TeraStitcher/wiki/Developments)).

#### XML descriptor for `TiledXY|2Dseries`
Download the example [here](https://www.dropbox.com/s/gqko06jtk7b89c9/xml_import.xml?dl=1).

<a href="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/screenshot-xml-2D.png"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/screenshot-xml-2D.png"></a>

##### `volume_format`
volume format identifier. For 2D-tiling over 2D image series (as in this case), it is `TiledXY|2Dseries` For 2D-tiling over 3D image series is `TiledXY|3Dseries`.
___
##### `input_plugin`
identifier of the I/O plugin to be used to read the image files.
___
##### `stacks_dir`
absolute path of the acquisition root directory.
___
##### `voxel_dims`
voxel dimensions (in microns*) along the three axes. The minus "-" sign indicates that the corresponding axis is rotated by 180°.
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> *You can use your own scale provided that you scale accordingly all the measures (i.e. [voxel size](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#voxel_dims), [origin](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#origin), and [mechanical displacements](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#mechanical_displacements)).

___
##### `origin`
origin (in millimeters*) of the reference system.
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> *You can use your own scale provided that you scale accordingly all the measures (i.e. [voxel size](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#voxel_dims), [origin](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#origin), and [mechanical displacements](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#mechanical_displacements)).

___
##### `mechanical_displacements`
estimated displacement (in microns*) between two adjacent stacks along `V` and `H` axes.
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> *You can use your own scale provided that you scale accordingly all the measures (i.e. [voxel size](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#voxel_dims), [origin](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#origin), and [mechanical displacements](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#mechanical_displacements)).

___
##### `stack_rows`
number of rows in the 2D matrix of tiles.
___
##### `stack_columns`
number of columns in the 2D matrix of tiles.
___
##### `stack_slices`
number of slices per tile. In the case of sparse matrices and incomplete tiles (sparse data), this is the maximum number of slices per tile. 
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> With the term "*slice*" we mean the tile image data sampled at a certain coordinate along `D` (or `Z`). For 2D image series, a slice does correspond to an image file, which is not necessarily true for 3D image series.

___
##### `N_CHANS`
number of channels
___
##### `N_BYTESxCHAN`
number of bytes used to code the voxels of one channel
___
##### `ROW,COL`
indices (starting from 0) of the position in the tile matrix of the stack of slices
___
##### `ABS_V`, `ABS_H`, `ABS_D`
estimated absolute position (in voxels) of the current tile in the image space respect to the origin. <br><br>_Before_ running the [Place tiles](https://github.com/abria/TeraStitcher/wiki/Step-5:-Place) step, this position is calculated using [`mechanical_displacements`](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#mechanical_displacements) for `X` and `Y` and assuming perfect alignment along `Z` (i.e., `ABS_D=0` for all tiles). <br><br>_After_ running the [Place tiles](https://github.com/abria/TeraStitcher/wiki/Step-5:-Place) step, this is the "globally optimal" tile position calculated by TeraStitcher and used to merge tiles in the [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step. 
___
##### `STITCHABLE`
whether the corresponding tile is stitchable or not ("no" for all tiles initially, but you can edit this later to exclude specific tiles from stitching).
___
##### `DIR_NAME`
relative path to `stacks_dir` of the folder containing the current tile. In other words, all image files for this tile should be stored within `stacks_dir`/`DIR_NAME`
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> No assumptions are made here about the directory name. If you provide an XML descriptor, you can name your directories as you prefer.

___
##### `IMG_REGEX`
regular expression used to select the image files within the stack folder indicated in [`DIR_NAME`](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#dir_name). For instance, if we have filenames like 123456_123456_123456.tiff, the regular expression to be used is `[0-9]+_[0-9]+_[0-9]+.tiff`. A good website to learn and try regular expressions is [RegExr](http://regexr.com/).<br>
If you do not need to use this functionality, you can omit this attribute or leave it blank `""`.<br>
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> **Supported starting from TeraStitcher v.1.9.x. This functionality allows importing _any_ possible `TiledXY` volume format, including bunches of image files stored in one single folder**.

___
##### `Z_RANGES`
available slices along `D` (or `Z`).<br>
For complete tiles, insert `"[0,N)"` where `N` = [stack_slices](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#stack_slices)<br>
For empty tiles, leave it blank `""`.<br>
For incomplete tiles, insert a sequence of intervals`"[a1,b1);...[ai,bi]"` separated by `;` where `[ai,bi)` is your ith interval containing slices from `ai` to `bi-1`.

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> incomplete tiles are supported for `TiledXY|2Dseries` only. Support for `TiledXY|3Dseries` is currently in development (see [Developments](https://github.com/abria/TeraStitcher/wiki/Developments)).

<br>

#### XML descriptor for `TiledXY|3Dseries`
Download the example [here](https://www.dropbox.com/s/naa7emdlyx2tgee/xml_import.xml?dl=1).

<a href="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/screenshot-xml-3D.png"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/screenshot-xml-3D.png"></a>

Please refer to [XML descriptor for `TiledXY|2Dseries`](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#xml-descriptor-for-tiledxy2dseries) for the xml attributes not described in this section.

##### `N_BLOCKS`
number of 3D image blocks in the current tile.
___
##### `BLOCK_SIZES`
comma-separated block dimensions. Blank if tile is empty.
___
##### `BLOCKS_ABS_D`
comma-separated block coordinates along `D` (or `Z`). Blank if tile is empty.
___
##### `N_CHANS`
number of channels in the current tile.
___
##### `N_BYTESxCHAN`
number of bytes per channel in the current tile.