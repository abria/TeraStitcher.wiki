We provide here a brief demonstration of the usage of the [command line interface](https://github.com/abria/TeraStitcher/wiki/User-Interface#-command-line-interface-cli) of TeraStitcher on a small example dataset available at [this link](https://drive.google.com/folderview?id=0B8KT_cRbCqAINmtZcUxjdG93cU0&usp=sharing&tid=0B8KT_cRbCqAITW1WSHhod2t2aDQ), where you can also find a batch script named `stitch.bat` to automatically perform the individual stitching steps described in this demo.

>  <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> New demos will be added soon to cover most of the use cases. Meanwhile, you can find other demos (both of command line and GUI usage) and usage details in the [Stitching pipeline](https://github.com/abria/TeraStitcher/wiki/Stitching-pipeline) section.

#### Command-line demo
1. download the example dataset from [this link](https://drive.google.com/folderview?id=0B8KT_cRbCqAINmtZcUxjdG93cU0&usp=sharing&tid=0B8KT_cRbCqAITW1WSHhod2t2aDQ). It is a `3`x`3` tiled mouse cerebellum image acquired using [CLSM](http://www.opticsinfobase.org/oe/abstract.cfm?uri=oe-20-18-20582). Each tile has size `512`x`512`x`1000` pixels and is stored as 2D tiff image series. Voxel size is `0.8`x`0.8`x`1.0` micrometers and reference system is `{Y, -X, Z}`. The volume has been compressed and divided into 7 rar volumes. Unrar them to a location which we will refer to as `<my_data>`.

2. [import the volume](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import) into TeraStitcher to generate metadata files and an XML descriptor named `xml_import.xml`:

        terastitcher --import --volin=<my_data> --volin_plugin="TiledXY|2Dseries" --imin_plugin="opencv2D" --ref1=y --ref2=-x --ref3=z --vxl1=0.8 --vxl2=0.8 --vxl3=1 --projout=xml_import

   Please note that we have set [`--volin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--volin_pluginstring) to `"TiledXY|2Dseries"` as the volume is tiled along `XY` and each tile is stored as a series of 2D tiffs (hence the usage of I/O plugin [opencv2D](https://github.com/abria/TeraStitcher/wiki/Built-in-Input%5COutput-plugins#opencv2d) which does support 2D tiff images).

   An equivalent command is

        terastitcher --import --volin=<my_data> --ref1=y --ref2=-x --ref3=z --vxl1=0.8 --vxl2=0.8 --vxl3=1

   where we have omitted optional user inputs as their default values are suited for our case (see [here](https://github.com/abria/TeraStitcher/wiki/User-Interface#step-1a-import-from-two-level-hierarchy-of-folders) for further details).

3. f