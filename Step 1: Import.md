You can import your volume into TeraStitcher either [from a two-level hierarchy of folders](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import#import-from-two-level-hierarchy-of-folders) or [from an XML descriptor](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import#import-from-xml-descriptor). See the   [Supported volume formats](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats) section for further details.
___
###Import from two-level hierarchy of folders

####Prerequisites
* a volume stored according a [two-level hierarchy of folders](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#two-level-hierarchy-of-folders) 
* an installed [TeraStitcher I/O plugin](https://github.com/abria/TeraStitcher/wiki/Built-in-Input%5COutput-plugins) supporting your image file format. You can also [write your own I/O plugin](https://github.com/abria/TeraStitcher/wiki/Developer's-guide).

####Inputs
* absolute path of volume root folder ([`--volin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--volinstring))
* reference system ([`--ref1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ref1string) [`--ref2`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ref2string) [`--ref3`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ref3string))
* voxel size ([`--vxl1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--vxl1real) [`--vxl2`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--vxl2real) [`--vxl3`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--vxl3real))

####Other inputs (optional)
* output XML descriptor filepath ([`--projout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projoutstring))
* volume format ([`--volin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--volin_pluginstring))
* whether data is sparse ([`--sparse_data`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--sparse_data))
* whether folders have to be re-scanned and metadata overwritten ([`--rescan`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--rescan))
* regular expression to filter image filenames ([`--imin_regex`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_regexstring))
* image file format plugin ([`--imin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--volin_pluginstring) [`--imin_plugin_params`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_plugin_paramsstring-advanced))

####Output
* metadata binary file `mdata.bin` stored in the volume root folder
* XML descriptor saved at [`--projout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projoutstring)
* 2D image named `test_middle_slice` and stored in the volume root folder. It contains a slice that spans the whole `XY` plane at `Z=N/2` where `N` is the highest `Z`-coordinate of the volume. Here, stitching is performed quickly using the nominal stage coordinates. This result is used primarily to visually check that TeraStitcher had correctly imported the volume. For advanced users, a careful inspection of tile borders in this slice can tell which is the extent of displacements between tiles and help tuning the region of search ([`--sV`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--svinteger-advanced) [`--sH`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--shinteger-advanced) [`--sD`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--sdinteger-advanced))

####Demo (command line)

    terastitcher --import --volin="C:/volume" --ref1=y --ref2=-x --ref3=z --vxl1=0.8 --vxl2=0.8 --vxl3=1 --volin_plugin="TiledXY|2Dseries"

####Demo (GUI)
asd
___
###Import from XML descriptor
####Prerequisites
* an [XML descriptor](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#xml-descriptors).
* an installed [TeraStitcher I/O plugin](https://github.com/abria/TeraStitcher/wiki/Built-in-Input%5COutput-plugins) supporting your image file format. You can also [write your own I/O plugin](https://github.com/abria/TeraStitcher/wiki/Developer's-guide).

####Inputs
* absolute path of the XML descriptor ([`--projin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projinstring))

####Other inputs (optional)
* output XML descriptor filepath ([`--projout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projoutstring))
* whether data is sparse ([`--sparse_data`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--sparse_data))
* whether folders have to be re-scanned and metadata overwritten ([`--rescan`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--rescan))
* regular expression to filter image filenames ([`--imin_regex`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_regexstring))
* image file format plugin ([`--imin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--volin_pluginstring) [`--imin_plugin_params`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_plugin_paramsstring-advanced))

####Output
Same as 

####Demo (command line)

    terastitcher --import --volin="C:/volume" --ref1=y --ref2=-x --ref3=z --vxl1=0.8 --vxl2=0.8 --vxl3=1 --volin_plugin="TiledXY|2Dseries"

####Demo (GUI)
asd