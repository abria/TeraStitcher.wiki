We provide here a brief demonstration of the usage of the [command line interface](https://github.com/abria/TeraStitcher/wiki/User-Interface#-command-line-interface-cli) of TeraStitcher and of the [Usage of Python with MPI and GPUs](https://github.com/abria/TeraStitcher/wiki/Demo-and-batch-scripts#use-python-mpi-and-gpus) to speedup computation intensive steps of the pipeline.

## Command-line demo

1. download the example dataset from [this link](https://drive.google.com/open?id=0Bw_NEuFt5pE6TEtQRkR6b2F0Q0U) (7 rar files) and unrar it to a location we will refer to as `<my_data>`. It is a `3`x`3` tiled mouse cerebellum image acquired using [CLSM](http://www.opticsinfobase.org/oe/abstract.cfm?uri=oe-20-18-20582). Each tile has size `512`x`512`x`1000` pixels and is stored as 2D tiff image series. Voxel size is `0.8`x`0.8`x`1.0` micrometers and reference system is `{Y, -X, Z}`. 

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
## Use Python, MPI and GPUs

1. check prerequisites for using [Python and MPI](https://github.com/abria/TeraStitcher/wiki/Multi-CPU-parallelization-using-MPI-and-Python-scripts#prerequisites) and [GPUs](https://github.com/abria/TeraStitcher/wiki/Multi-GPU-parallelization-using-CUDA#prerequisites)

2. create a working directory 

3. download the test dataset from [this link](https://drive.google.com/file/d/1lvT5aXjcIXVIWocaVNo4hqEUXJsfDjJi/view?usp=sharing) (1,3 GB) and extract it in the working directory (a subdirectory _tostitch_ will be created containing 54 subdirectories)

4. download the file `xml_import.xml` from [this link](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/ETYWnlOXTftJsTlTLVYVnaUB9in8Y0FIg1-jrkcCBSrezg?e=Z3cupW), modify it specifying the actual complete path of the directory _tostitch_ at line 4 (attribute `value` of tag `stacks_dir`) and put it in the working directory (see snapshot below) <br><br> <img src="https://github.com/abria/TeraStitcher/blob/gh-pages/images/test_xml_import.png" width=70% height=70%>

5. download from [this link](https://github.com/abria/TeraStitcher/wiki/Binary-packages#terastitcher-portable-command-line-version) the zip for your platform (Windows, Linux, MacOS X) containing the precompiled binaries of executables:<br><br>
`terastitcher` (minimum required version: `1.11.6`)<br>
`teraconverter`(minimum required version: `3.1.19`)<br>
`mergedisplacements` (minimum required version: `1.0.0`)

6. download from [this link](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/ESpl5jRw1chIsEAH-shQWYoB9caCgPMJhzijqoNZ5vR2RQ?e=BJ30ed) the Python script that executes in parallel multiple instances of TeraStitcher

7. test sequential execution of [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step _without_ CUDA (on Windows '/' should be changed with '\\')

        ./terastitcher -2 --projin=./xml_import.xml --projout=./xml_displcomp_seq.xml --sV=58 --sH=33 --sD=0 --noprogressbar

8. test parallel execution of [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step _without CUDA_ (the command specifies a 2-way parallelism, to increase parallelism just change the value of option `-np`; on Windows use `mpiexec` and '/' should be changed with '\\')

       mpirun -np 3 python ./parastitcher.py -2 --projin=./xml_import.xml --projout=./xml_displcomp_par2.xml --sV=58 --sH=33 --sD=0 > ./step2par2.txt

   in the file `step2par2.txt` you find all details of execution including the total elapsed time.

9. set the use of NVIDIA GPU<br>
on Linux, MacOS X: `export USECUDA_X_NCC=1`<br>
on Windows: `set USECUDA_X_NCC=1`

10. test sequential execution of [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step _with_ CUDA (on Windows '/' should be changed with '\\')

        ./terastitcher -2 --projin=./xml_import.xml --projout=./xml_displcomp_seq_cuda.xml --sV=58 --sH=33 --sD=0 --noprogressbar

11. test parallel execution of [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step _with_ CUDA (the command specifies a 2-way parallelism, to increase parallelism just change the value of option -np; on Windows use `mpiexec` and '/' should be changed with '\\')

        mpirun -np 3 python ./parastitcher.py -2 --projin=./xml_import.xml --projout=./xml_displcomp_par2_cuda.xml --sV=58 --sH=33 --sD=0 > ./step2par2_cuda.txt

    consider that with just one NVIDIA GPU does not make sense to test more than a 2-way parallelism

12. prepare for test execution of the [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step<br>
In the working directory create the directory _stitched_<br>
Create the subdirectories _seq_ and _par_ of the directory _stitched_<br>

13. Download the file `xml_merging.xml` from [this link](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/EacRE5YhzTdAvsR_H8hTU6AB_-kpx_27fGw-QSnBuHUSzg?e=HHucZ6), modify it specifying the actual complete path of the directory _tostitch_ at line 4 (attribute `value` of tag `stacks_dir`) as done at step 3, and put it in the working directory

14. test sequential execution of the [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step (on Windows '/' should be changed with '\\')

        ./terastitcher -6 --projin=./xml_merging.xml --volout_plugin="TiledXY|3Dseries" --volout=./stitched/seq --resolutions=012 --slicewidth=256 --sliceheight=256 --slicedepth=256 --isotropic --noprogressbar

15. test parallel execution of the [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step (the command specifies a 2-way parallelism, to increase parallelism just change the value of option `-np`; on Windows use `mpiexec` and '/' should be changed with '\\')

        mpirun -np 3 python ./parastitcher.py -6 --projin=./xml_merging.xml --volout_plugin="TiledXY|3Dseries" --volout=./stitched/par --resolutions=012 --slicewidth=256 --sliceheight=256 --slicedepth=256 --isotropic > ./step6par2.txt

    in the file `step6par2.txt` you find all details of execution including the total elapsed time.





