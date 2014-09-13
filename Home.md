# TeraStitcher
A tool for fast automatic 3D-stitching of teravoxel-sized microscopy images

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/master/artworks/overview.png" width="95%" height="95%">

[(BMC Bioinformatics 2012, 13:316)](http://www.biomedcentral.com/1471-2105/13/316) 

Developed by:
* [Alessandro Bria](https://github.com/abria) ([email](mailto:a.bria@unicas.it), Post-Doctoral Fellow at University of Cassino and L.M., Cassino (Italy)
* Giulio Iannello ([email](mailto:g.iannello@unicampus.it), Full Professor at University Campus Bio-Medico of Rome, Rome (Italy)

***

![warning](http://www.drnobstoyworld.com/images/pictures/warning_symbol.gif) The entire repository and wiki is going to be moved from Google Code to GitHub. Please be patient meanwhile :-).

***

![news](http://www.gifandgif.com/gif_animate/Update/update%20(4).gif) Last update on April 8th, 2014. See [changelog](https://svn.janelia.org/penglab/projects/vaa3d_tools/released_plugins/v3d_plugins/terastitcher/changelog.txt) for details.

***

### Main features

* designed for very large images (terabyte-sized or more)
* fast and reliable stitching based on a multi-MIP approach
* typical memory requirement of ~2 Gigabytes or less
* both 3D and 2D stitching supported
* support for image files bigger than 2 GB
* data subset selection
* support for sparse data
* regular expression based matching for image filenames
* i/o plugin-based architecture