In the following section we describe how the volume tiles should be arranged on the disk in order to be imported in TeraStitcher. Alternatively, you can use your own structure and provide a valid XML file like described in the [XML section](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#usexml)

## Two-level hierarchical folder structure

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-tiled.png">

  | Description
------------- | -------------
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-R.png" width="100"> | Root directory containing all the acquisition’s files and where metadata files (i.e. xml files and preview images) are usually stored.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-1.png" width="80"> | First  level in the folder hierarchy and named as `FFFFFF` (6 digits). It contains one row or one column of tiles which share the coordinate `FFFFFF` measured in tenths of micron along the first axis of the used reference system.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-2.png" width="80"> | Second level in the folder hierarchy and named as `FFFFFF_SSSSSS` (6 + 6 digits). It may be empty (empty tile) or contain one stack of images having coordinates `FFFFFF` and `SSSSSS` along the first and second axes of the used reference system, respectively.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-F.png" width="80"> | Image file. Both 2D and 3D image files are supported (for the specific image format, please refer to the [Built-in I/O plugins](https://github.com/abria/TeraStitcher/wiki/Built-in-I-O-plugins) section.

## Usexml