<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/pipeline-import.png" width="100%">

####Prerequisites
* a volume stored according a [two-level hierarchy of folders](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#two-level-hierarchy-of-folders) or, alternatively, an [XML descriptor](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#xml-descriptors).
* an installed [TeraStitcher I/O plugin](https://github.com/abria/TeraStitcher/wiki/Built-in-Input%5COutput-plugins) supporting your image file format. You can also [write your own I/O plugin](https://github.com/abria/TeraStitcher/wiki/Developer's-guide).

####Input
* a file n

####Output
* a file named `test_middle_slice` stored in the volume root folder. It contains a slice that spans the whole XY plane at `Z=N/2` where `N` is the highest `Z`-coordinate of the volume. This slice is stitched using the nominal stage coordinates by stitching all the 

####Command

    terastitcher -t --volin="%CD%" --ref1=y --ref2=-x --ref3=z --vxl1=0.8 --vxl2=0.8 --vxl3=1 --projout=xml_import --sparse_data --volin_plugin="TiledXY|3Dseries" --imin_plugin="tiff3D"

####Procedure for XML volume descriptor
1. Clone the reposito