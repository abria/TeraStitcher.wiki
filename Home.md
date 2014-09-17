# TeraStitcher
> A tool for fast automatic 3D-stitching of teravoxel-sized microscopy images [(BMC Bioinformatics 2012, 13:316)](http://www.biomedcentral.com/1471-2105/13/316)

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/overview.png" width="95%" height="95%">

TeraStitcher  is a free tool that enables the stitching of Teravoxel-sized tiled microscopy images even on workstations with relatively limited resources of memory (\<8 GB) and processing power. It exploits the knowledge of approximate tile positions and uses ad-hoc strategies and algorithms designed for such very large datasets. The produced images can be saved into a multiresolution representation to be efficiently visualized (see <a href="https://github.com/abria/TeraStitcher/wiki/Vaa3D-TeraFly">Vaa3D-TeraFly</a>) and processed.

<p>Images for this research were produced by the <a href="http://www.lens.unifi.it/index.php?include=research/dynamic_research&researcharea=Biophysics&active=research&menu=research/biophysics/biophysics_menu">Biophisics lab</a> of <a href="http://www.lens.unifi.it/">LENS</a>. The software was developed by the Integrated Research Centre of <a href="http://www.unicampus.it/">University Campus Bio-Medico of Rome</a> (Italy).</p>

## Quick navigation
<a href="https://github.com/abria/TeraStitcher/wiki/Download-and-install"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon_setup.png"  width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/Download-and-install">Download and install</a>
------------- | -------------
<a href="https://github.com/abria/TeraStitcher/wiki/User's-guide"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon_help.png" width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/User's-guide">User's guide</a>
<a href="https://github.com/abria/TeraStitcher/wiki/Developer's-guidee"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon_contribute.png" width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/Developer's-guide">Developer's guide</a>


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

<div style="float:left"> <img style="margin:0; padding=0" src="https://avatars2.githubusercontent.com/u/8734882?v=2&s=460" width="70" height="70"></div>
<div style="float:left; margin-top:5px; margin-left:10px; padding-top=0px;"><a href="https://github.com/abria" class="user-mention">Alessandro Bria</a> (<a href="mailto:a.bria@unicas.it">a.bria@unicas.it</a>)<br>
Post-doctoral Fellow at University of Cassino and L.M. (Italy)<br>
<i>Main developer</i></div>
<div style="clear: both"></div><br>

<div style="float:left"> <img style="margin:0; padding=0" src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/giannello.jpg" width="70" height="70"></div>
<div style="float:left; margin-top:5px; margin-left:10px; padding-top=0px;"><a href="http://www.grid.unina.it/individual/iannello/" class="user-mention">Giulio Iannello</a> (<a href="mailto:g.iannello@unicampus.it">g.iannello@unicampus.it</a>)<br>
Full Professor at University Campus Bio-Medico of Rome (Italy)<br>
<i>Supervisor and co-developer</i></div>
<div style="clear: both"></div><br>

<div style="float:left"> <img style="margin:0; padding=0" src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/lonofri.jpg" width="70" height="70"></div>
<div style="float:left; margin-top:5px; margin-left:10px; padding-top=0px;"><a href="https://www.linkedin.com/pub/leonardo-onofri/30/a1b/783" class="user-mention">Leonardo Onofri</a> (<a href="mailto:leonardonofri@gmail.com">leonardonofri@gmail.com</a>)<br>
Post-doctoral Fellow at University Campus Bio-Medico of Rome (Italy)<br>
<i>Co-developer</i></div>

<div style="clear: both"></div>