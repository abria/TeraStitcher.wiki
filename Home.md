#  ![](https://code.google.com/p/terastitcher/logo?cct=1344094330) TeraStitcher
A tool for fast automatic 3D-stitching of teravoxel-sized microscopy images [(BMC Bioinformatics 2012, 13:316)](http://www.biomedcentral.com/1471-2105/13/316) 

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/master/artworks/overview.png" width="50%" height="50%">

Developed by:
* _Alessandro Bria_ (email: a.bria@unicas.it), Post-Doctoral Fellow at University of Cassino and L.M., Cassino (Italy)
* _Giulio Iannello_ (email: g.iannello@unicampus.it), Full Professor at University Campus Bio-Medico of Rome, Rome (Italy)

***

![warning](http://www.drnobstoyworld.com/images/pictures/warning_symbol.gif) The entire repository and wiki is going to be moved from Google Code to GitHub. Please be patient meanwhile :-).

***

![news](http://www.gifandgif.com/gif_animate/Update/update%20(4).gif) Last update on April 8th, 2014. See [changelog](https://svn.janelia.org/penglab/projects/vaa3d_tools/released_plugins/v3d_plugins/terastitcher/changelog.txt) for details.

***

### Current Stable Release

* [TeraStitcher-1.4.0-Windows-x64](https://drive.google.com/uc?id=0B8KT_cRbCqAIN3dPLXBlQ3hJa2M&export=download)
* [TeraStitcher-1.4.0-Ubuntu-x86_x64](https://drive.google.com/uc?id=0B8KT_cRbCqAITUV0ejB3THR2TkE&export=download)

***

### Features
* fast and reliable stitching based on a multi-MIP approach
* typical memory requirement of ~2 Gigabytes for 1 Teravoxel-sized dataset
* full control over memory usage and stitching parameters
* user can select just a subvolume to be stitched only
* stitching steps separable by loading/saving metadata from/to XML project file
* SPIM artifacts removal option (experimental)
* 2D stitching (experimental) ![](http://www.animatedgif.net/new/new2_e0.gif)
* channel selection for RGB images ![](http://www.animatedgif.net/new/new2_e0.gif)
* regular expression based matching for image filenames ![](http://www.animatedgif.net/new/new2_e0.gif)
* support for image files bigger than 2 GB ![](http://www.animatedgif.net/new/new2_e0.gif)

***
 
### Help
An online help is available in the [Google Code Wiki](http://code.google.com/p/terastitcher/wiki/Home?tm=6 Wiki).

***

### Availability
The tool is available both as a standalone application (with command-line interface) and as a plugin (with GUI) for the free software [Vaa3D](http://www.vaa3d.org). 

#### Binaries
You can find the precompiled binaries of both the standalone application and the Vaa3D plugin in the [Downloads](https://drive.google.com/folderview?id=0B8KT_cRbCqAITW1WSHhod2t2aDQ&usp=sharing) section.

#### Sources
The source code of the TeraStitcher standalone version is available by checking out from the googlecode SVN repository:
> svn checkout http://terastitcher.googlecode.com/svn/trunk/ terastitcher-standalone

The source code of the TeraStitcher plugin for Vaa3D is available by checking out from the Vaa3D SVN repository:
> svn checkout https://svn.janelia.org/penglab/projects/vaa3d_tools/released_plugins/v3d_plugins/terastitcher terastitcher-Vaa3D-plugin

However, we strongly encourage to follow the instructions provided in the [Vaa3D project page](https://code.google.com/p/vaa3d/) about how to build both Vaa3D and its plugins.

***

### Licensing
We provide both source code and binaries for non-commercial purposes only and we require that our work is cited in user's related studies and publications, if any. A short license agreement which encloses this clause is provided in the header of every source file as well as in the binary packages.<br><br>See the [LICENSE](http://code.google.com/p/terastitcher/wiki/License) page for further information.