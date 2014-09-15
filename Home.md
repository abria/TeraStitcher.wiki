# TeraStitcher
> A tool for fast automatic 3D-stitching of teravoxel-sized microscopy images [(BMC Bioinformatics 2012, 13:316)](http://www.biomedcentral.com/1471-2105/13/316)

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/overview.png" width="95%" height="95%">

TeraStitcher  is a free tool that enables the stitching of Teravoxel-sized tiled microscopy images even on workstations with relatively limited resources of memory (\<8 GB) and processing power. It exploits the knowledge of approximate tile positions and uses ad-hoc strategies and algorithms designed for such very large datasets. The produced images can be saved into a multiresolution representation to be efficiently visualized (see <a href="https://github.com/abria/TeraStitcher/wiki/Vaa3D-TeraFly">Vaa3D-TeraFly</a>) and processed.

<p>Images for this research were produced by the <a href="http://www.lens.unifi.it/index.php?include=research/dynamic_research&researcharea=Biophysics&active=research&menu=research/biophysics/biophysics_menu">Biophisics lab</a> of <a href="http://www.lens.unifi.it/">LENS</a>. The software was developed by the Integrated Research Centre of <a href="http://www.unicampus.it/">University Campus Bio-Medico of Rome</a> (Italy).</p>

## Quick navigation
<ul><li><a href="https://github.com/abria/TeraStitcher/wiki" style="font-weight: bold;">GitHub Wiki</a></li>
<li><a href="https://github.com/abria/TeraStitcher/wiki/Download-and-install">Download and install</a></li>
<li><a href="https://github.com/abria/TeraStitcher/wiki/User's-guide">User's guide</a></li>
<li><a href="https://github.com/abria/TeraStitcher/wiki/Developer's-guide">Developer's guide</a></li>
<li><a href="">License</a></li>
</ul>

## Main features
<ul>
<li>designed for very large images (TeraByte-sized or more)</li>
<li>fast and reliable 3D stitching based on a multi-MIP approach</li>
<li>typical memory requirement <8 GigaBytes</li>
<li>2D stitching also supported (experimental)</li>
<li>support for image files bigger than 2 GB</li>
<li>regular expression based matching for image file names</li>
<li>data subset selection</li>
<li>sparse data support <img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"></li>
<li>i/o plugin-based architecture <img src="http://www.animatedgif.net/new/new2_e0.gif" class="imgreset"></li>
</ul>
## Contributors

<img src="https://avatars2.githubusercontent.com/u/8734882?v=2&s=460" width="70" height="70"><br>
[Alessandro Bria](https://github.com/abria) (email: [a.bria@unicas.it](mailto:a.bria@unicas.it))<br>
Post-Doctoral Fellow at University of Cassino and L.M. (Italy)<br>
_Main developer_

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/giannello.jpg" width="70" height="70"><br>
[Giulio Iannello](http://www.grid.unina.it/individual/iannello/) (email: [g.iannello@unicampus.it](mailto:g.iannello@unicampus.it))<br>
Full Professor at University Campus Bio-Medico of Rome, Rome (Italy)
_Supervisor and co-developer_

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
* i/o plugin-based architecture ![](http://www.animatedgif.net/new/new2_e0.gif)