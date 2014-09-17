####Prerequisites
* a volume stored according a two-level hierarchy of folders or, alternatively, an XML volume descriptor (see [Supported volume formats](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats)).
* an installed TeraStitcher I/O plugin suited for your image file format (see [Built-in I/O plugins](https://github.com/abria/TeraStitcher/wiki/Built-in-Input%5COutput-plugins)). You can also write your own I/O plugin (see [Developer's guide](https://github.com/abria/TeraStitcher/wiki/Developer's-guide)).

####Input
* a file n

####Output
* a file named `test_middle_slice` stored in the volume root folder. It contains a slice that spans the whole XY plane at `Z=N/2` where `N` is the highest `Z`-coordinate of the volume. This slice is stitched using the nominal stage coordinates by stitching all the 

####Command

    terastitcher -t --volin="%CD%" --ref1=y --ref2=-x --ref3=z --vxl1=0.8 --vxl2=0.8 --vxl3=1 --projout=xml_import --sparse_data --volin_plugin="TiledXY|3Dseries" --imin_plugin="tiff3D"

####Procedure for XML volume descriptor
1. Clone the reposito