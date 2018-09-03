# TeraStitcher
> A tool for fast automatic 3D-stitching of teravoxel-sized microscopy images [(BMC Bioinformatics 2012, 13:316)](http://www.biomedcentral.com/1471-2105/13/316)

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/overview.png" width="95%" height="95%">

TeraStitcher  is a free tool that enables the stitching of Teravoxel-sized tiled microscopy images even on workstations with relatively limited resources of memory (\<8 GB) and processing power. It exploits the knowledge of approximate tile positions and uses ad-hoc strategies and algorithms designed for such very large datasets. The produced images can be saved into a multiresolution representation to be efficiently visualized (see <a href="https://github.com/abria/TeraStitcher/wiki/TeraFly">TeraFly</a>) and processed.

<p>Images for this research were produced by the <a href="http://www.lens.unifi.it/index.php?include=research/dynamic_research&researcharea=Biophysics&active=research&menu=research/biophysics/biophysics_menu">Biophisics lab</a> of <a href="http://www.lens.unifi.it/">LENS</a>. The software was developed by the Department of Engineering of <a href="http://www.unicampus.it/">University Campus Bio-Medico of Rome</a> (Italy).</p>

## Quick navigation
<a href="https://github.com/abria/TeraStitcher/wiki/Download-and-install"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon_setup.png"  width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/Download-and-install">Download and install</a>
------------- | -------------
<a href="https://github.com/abria/TeraStitcher/wiki/User's-guide"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon_help.png"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/User's-guide">**User's guide**</a>
<a href="https://github.com/abria/TeraStitcher/wiki/Developer's-guide"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon_contribute.png"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/Developer's-guide">**Developer's guide**</a>

## Main features
* designed for images exceeding the TeraByte size
* fast and reliable 3D stitching based on a multi-MIP approach
* typical memory requirement below 4 GB (8 at most)
* 2D stitching (single slice images) supported
* regular expression based matching for image file names
* data subset selection
* sparse data support
* i/o plugin-based architecture
* stitching of multi-channel images
* support for big tiff files (> 4 GB) 
* HDF5-based formats
* parallelization on multi-core platform <img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset">
* fast alignment computation on NVIDIA GPUs <img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset">

## News
<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2018-08-31. Added support for executing the computation intensive alignment step on NVIDIA GPUs (see section XX the [TeraTools documentation](https://www.dropbox.com/s/0qmp1o27rcebnrp/TeraTools.pdf?dl=1) for details). See the [this page](https://github.com/abria/TeraStitcher/wiki/Demo-and-batch-scripts#use-python-mpi-and-gpus) for a demo of this feature.<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2018-08-31. Added parallel execution of multiple TeraStitcher instances with MPI and the MPI Python inteface mpi4py (see section XX the [TeraTools documentation](https://www.dropbox.com/s/0qmp1o27rcebnrp/TeraTools.pdf?dl=1) for details). See the [this page](https://github.com/abria/TeraStitcher/wiki/Demo-and-batch-scripts#use-python-mpi-and-gpus) for a demo of this feature. <br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2018-04-07. New version 1.10.12 improves the loading of unstitched subvolumes. See the latest [binary](https://github.com/abria/TeraStitcher/wiki/Binary-packages) release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2018-03-01. New version 1.10.11 improves the precision of computed tile displacements. See the latest [binary](https://github.com/abria/TeraStitcher/wiki/Binary-packages) release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2017-10-13. New version 1.10.8 fixes a bug that could cause to generate incorrect Big TIFFs. See the latest [binary](https://github.com/abria/TeraStitcher/wiki/Binary-packages) release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2017-06-19. New version 1.10.3 fixes a major bug of previous versions 1.10.x that might cause the Merge step to crash when using the GUI executable. See the latest [binary](https://github.com/abria/TeraStitcher/wiki/Binary-packages) release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2017-05-04. New version 1.10.0 comes along with a re-designed Merge step (multi-channel stitching, X,Y,Z,C(hannel) volume-of-interest selection), major changes to the GUI (easier Import step, and more options in the Merge step) and more supported formats in output (Imaris HDF5, BigDataViewer HDF5). See the latest [binary](https://github.com/abria/TeraStitcher/wiki/Binary-packages) release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2017-04-13. New version 1.9.70 fixes many bugs related to big tiffs and multi-channel images (some bugs were signaled directly by users: thanks!). See the latest [binary](https://github.com/abria/TeraStitcher/wiki/Binary-packages) release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2016-09-30. New version 1.9.63 adds support for Big TIFF (tif files larger than 2 GB) and fixes a RAM allocation issue in the GUI when doing 2D stitching. See the latest [binary](https://github.com/abria/TeraStitcher/wiki/Binary-packages) release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2016-09-06. New version 1.9.62 adds advanced libtiff compression options [`--libtiff_uncompress`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--libtiff_uncompress-advanced) and [`--libtiff_rowsperstrip`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--libtiff_rowsperstrip-advanced) and fixes a bug in the GUI when doing 2D stitching. See the latest [binary](https://github.com/abria/TeraStitcher/wiki/Binary-packages) release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2016-05-03. Support for parallel execution of [TeraConverter](https://github.com/abria/TeraStitcher/wiki/TeraConverter), see [`--parallel`](https://github.com/abria/TeraStitcher/wiki/TeraConverter#--parallel) option.

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2016-04-18. New version 1.9.61 with standalone installers for Windows, Linux and MacOS! See the latest [binary](https://github.com/abria/TeraStitcher/wiki/Binary-packages) release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2015-12-21. New version 1.9.5 with Qt-based GUI! See the latest [binary](https://github.com/abria/TeraStitcher/wiki/Binary-packages) release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2015-01-18. New version 1.9.1 allows importing bunches of image files stored in one single folder and, more generally, _any_ other customized tiles arrangement! See the new [`IMG_REGEX`](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#img_regex) xml attribute and [download](https://github.com/abria/TeraStitcher/wiki/Download-and-install) the latest release!.<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2014-12-11. New version 1.8.0 is out! See the [changelog](https://github.com/abria/TeraStitcher/blob/master/changelog.txt) and [download](https://github.com/abria/TeraStitcher/wiki/Download-and-install) the latest release!<br>

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2014-12-11. Removed dependency from OpenCV library! The build process has never been so smooth (no 3rd party library dependencies)!

<img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"> 2014-11-11. Added [TeraConverter](https://github.com/abria/TeraStitcher/wiki/TeraConverter) utility.

## Contributors

<div style="float:left"> <img style="margin:0; padding=0" src="https://avatars2.githubusercontent.com/u/8734882?v=2&s=460" width="70" height="70"></div>
<div style="float:left; margin-top:5px; margin-left:10px; padding-top=0px;"><a href="https://github.com/abria" class="user-mention">Alessandro Bria</a> (<a href="mailto:a.bria@unicas.it">a.bria@unicas.it</a>)<br>
Post-doctoral Fellow at University of Cassino and L.M. (Italy)<br>
<i>Main developer and Website Maintainer</i></div>
<div style="clear: both"></div><br>

<div style="float:left"> <img style="margin:0; padding=0" src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/giannello.jpg" width="70" height="70"></div>
<div style="float:left; margin-top:5px; margin-left:10px; padding-top=0px;"><a href="http://www.grid.unina.it/individual/iannello/" class="user-mention">Giulio Iannello</a> (<a href="mailto:g.iannello@unicampus.it">g.iannello@unicampus.it</a>)<br>
Full Professor at University Campus Bio-Medico of Rome (Italy)<br>
<i>Supervisor and co-developer</i></div>
<div style="clear: both"></div><br>

<div style="float:left"> <img style="margin:0; padding=0" src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/rvalenti.jpeg" width="70"></div>
<div style="float:left; margin-top:5px; margin-left:10px; padding-top=0px;"><a href="https://github.com/vrvalentiroberto" class="user-mention">Roberto Valenti</a> (<a href="mailto:r.valenti@unicampus.it">r.valenti@unicampus.it</a>)<br>
Software Developer at University Campus Bio-Medico of Rome (Italy)<br>
<i>Co-developer</i></div>
<div style="clear: both"></div><br>

<div style="clear: both"></div>