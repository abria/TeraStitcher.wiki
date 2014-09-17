In the following section we describe how the volume tiles should be arranged on the disk in order to be imported in TeraStitcher. Alternatively, you can use your own structure and provide a valid XML file like described in the [Other folder structures](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#other-folder-structures) section.

 <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="40"> | This section does not deal with the supported image file formats. It just describes how to make TeraStitcher import your tile organization and it does not depend on any specific file format. Please refer to the [Built-in I/O plugins](https://github.com/abria/TeraStitcher/wiki/Built-in-I-O-plugins) section for the list of supported image file formats
------------- | -------------

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> .

## Two-level hierarchical folder structure

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-tiled.png">

  | Description
------------- | -------------
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-R.png" width="180"> | Root directory containing all the acquisition’s folders and files.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-1.png"> | First  level in the folder hierarchy and named as `FFFFFF` (6 digits). It contains one row or one column of tiles which share the coordinate `FFFFFF` along the first axis of the used reference system.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-2.png"> | Second level in the folder hierarchy and named as `FFFFFF_SSSSSS` (6 + 6 digits). It may be empty (empty tile) or contain one stack of images which share the coordinates `FFFFFF` and `SSSSSS` along the first and second axes of the used reference system, respectively.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-F.png"> | Image file named as `ZZZZZZ` (6 digits) corresponding to the coordinate along the Z axis. Both 2D and 3D image files are supported. As to the specific image format (e.g. `.tif`, `.jpe`), please refer to the [Built-in I/O plugins](https://github.com/abria/TeraStitcher/wiki/Built-in-I-O-plugins) section.
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/format-RS.png"> | Reference system used. In this example, the reference system is `(V,H,D)` (or, equivalently, `(Y,X,Z)`). More generally, it could be any combination of axes provided that the third axis is always `D` (or, equivalently, `Z`).

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> Coordinates `FFFFFF`, `SSSSSS` and `ZZZZZZ` should be expressed in tenths of microns. However, you can use your own scale provided that you will scale accordingly all the other measures inputted to the tool (e.g. voxel size, origin).

## Other folder structures
asd