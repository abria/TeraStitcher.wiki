We provide here a brief demonstration of the usage of both the [command line interface](https://github.com/abria/TeraStitcher/wiki/User-Interface#-command-line-interface-cli) of TeraStitcher and the [graphical user interface](https://github.com/abria/TeraStitcher/wiki/User-Interface#-graphical-user-interface-gui) of Vaa3D-TeraStitcher. This demo is performed on a small example dataset available at [this link](https://drive.google.com/folderview?id=0B8KT_cRbCqAINmtZcUxjdG93cU0&usp=sharing&tid=0B8KT_cRbCqAITW1WSHhod2t2aDQ).

>  <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> New demos will be added soon to cover most of the use cases. Meanwhile, you can find other demos (both of command line and GUI usage) and usage details in the [Stitching pipeline](https://github.com/abria/TeraStitcher/wiki/Stitching-pipeline) section.

<br>
#### Command-line demo
1. download the example dataset from [this link](https://drive.google.com/folderview?id=0B8KT_cRbCqAINmtZcUxjdG93cU0&usp=sharing&tid=0B8KT_cRbCqAITW1WSHhod2t2aDQ) (7 rar files) and unrar it to a location we will refer to as `<my_data>`. It is a `3`x`3` tiled mouse cerebellum image acquired using [CLSM](http://www.opticsinfobase.org/oe/abstract.cfm?uri=oe-20-18-20582). Each tile has size `512`x`512`x`1000` pixels and is stored as 2D tiff image series. Voxel size is `0.8`x`0.8`x`1.0` micrometers and reference system is `{Y, -X, Z}`. 

2. [import the volume](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import) into TeraStitcher to generate metadata files and an XML descriptor named `xml_import.xml`:

        terastitcher --import --volin=<my_data> --volin_plugin="TiledXY|2Dseries" --imin_plugin="tiff2D" --ref1=y --ref2=-x --ref3=z --vxl1=0.8 --vxl2=0.8 --vxl3=1 --projout=xml_import

   Please note that we have set [`--volin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--volin_pluginstring) to `"TiledXY|2Dseries"` as the volume is tiled along `XY` and each tile is stored as a series of 2D tiffs (hence the usage of I/O plugin [tiff2D](https://github.com/abria/TeraStitcher/wiki/Built-in-Input%5COutput-plugins#tiff2d) which does support 2D tiff images).

   BTW, we could have performed the same operation simply by:

        terastitcher --import --volin=<my_data> --ref1=y --ref2=-x --ref3=z --vxl1=0.8 --vxl2=0.8 --vxl3=1

   where we omitted optional user inputs and their default values (see [here](https://github.com/abria/TeraStitcher/wiki/User-Interface#step-1a-import-from-two-level-hierarchy-of-folders) for further details).

3. an image is stored at `<my_data>/test_middle_slice.tif` containing a subset of the volume stitched using nominal stage coordinates. This way, you can visually check whether TeraStitcher had correctly imported the volume before proceeding to the next step.

4. [align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) tiles, i.e. find a series of displacements (one per layer: layers divide the volume along `Z`) for each pair of adjacent tiles:

        terastitcher --displcompute --projin=<my_data>/xml_import.xml --subvoldim=100 --projout=xml_displcomp

   where we have set layer thickness [`--subvoldim`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--subvoldiminteger) to `100` as it is a good compromise between RAM usage and computational effort.

   BTW, we could have performed the same operation simply by:

        terastitcher --displcompute --projin=<my_data>/xml_import.xml

   where we omitted optional user inputs and their default values (see [here](https://github.com/abria/TeraStitcher/wiki/User-Interface#step-2-align) for further details).

5. [project](https://github.com/abria/TeraStitcher/wiki/Step-3:-Project) displacements so that the "most reliable" displacement is generated for each pair of adjacent tiles:

        terastitcher --displproj --projin=<my_data>/xml_displcomp.xml --projout=xml_displproj

   or, equivalently, by:

        terastitcher --displproj --projin=<my_data>/xml_displcomp.xml

6. [threshold](https://github.com/abria/TeraStitcher/wiki/Step-4:-Threshold) displacements according to a given reliability threshold between `0`(unreliable) and `1`(reliable):

        terastitcher --displthres --projin=<my_data>/xml_displproj.xml --projout=xml_displthres --threshold=0.7

   or, equivalently, by:

        terastitcher --displthres --projin=<my_data>/xml_displproj.xml

7. [place](https://github.com/abria/TeraStitcher/wiki/Step-5:-Place) tiles:

        terastitcher --placetiles --projin=<my_data>/xml_displthres.xml --projout=xml_merging

   or, equivalently, by:

        terastitcher --placetiles --projin=<my_data>/xml_displthres.xml

8. [merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) tiles into a 5-level multiresolution representation where each level is stored as a series of 3D tiffs:

        terastitcher --merge --projin=<my_data>/xml_merging.xml --volout=<my_stitched_data> --resolutions=01234 --volout_plugin="TiledXY|3Dseries" --imout_plugin="tiff3D" --imout_format="tif" 

   or, equivalently, by:

        terastitcher --merge --projin=<my_data>/xml_merging.xml --volout=<my_stitched_data> --resolutions=01234

   Please note that there are [many other ways](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge#demo-command-line) to store stitched data. 

<br><br>
#### Vaa3D-TeraStitcher demo

Download the .zip at [this link](https://www.dropbox.com/s/magfhhteh9j05o5/demo1-stitching.zip?dl=1) which contains both instructions and materials for this demo.