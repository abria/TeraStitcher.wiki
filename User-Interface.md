TeraStitcher' User Interface (UI) is based on the stitching processing pipeline we have designed. Please give a look at the [Stitching pipeline](https://github.com/abria/TeraStitcher/wiki/Stitching-pipeline) section before proceeding to read this page.

___
### Quick navigation
<a href="https://github.com/abria/TeraStitcher/wiki/User-Interface#-command-line-interface-cli"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon-cli.png"  width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/User-Interface#-command-line-interface-cli">Command-Line Interface</a>
------------- | -------------
<a href="https://github.com/abria/TeraStitcher/wiki/User-Interface#-graphical-user-interface-gui"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon-GUI.png" width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/User-Interface#-graphical-user-interface-gui">**Graphical User Interface**</a>
<a href="https://github.com/abria/TeraStitcher/wiki/User-Interface#-basic-user-inputs"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon-basic-inputs.png" width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/User-Interface#-basic-user-inputs">**Basic user inputs**</a>
<a href="https://github.com/abria/TeraStitcher/wiki/User-Interface#-advanced-user-inputs"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon-advanced.png" width="60"></a> | <a href="https://github.com/abria/TeraStitcher/wiki/User-Interface#-advanced-user-inputs">**Advanced user inputs**</a>
___
### <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon-cli.png"  width="25"> Command-Line Interface (CLI)
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> Click on the desired step for further info. Optional inputs are encapsulated in square brackets [` `]. All other inputs are mandatory.

##### [Step 1a: Import from two-level hierarchy of folders](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import)
`terastitcher --import`
[`--volin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--volinstring)
[`--ref1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ref1string)
[`--ref2`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ref2string)
[`--ref3`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ref3string)
[`--vxl1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--vxl1real)
[`--vxl2`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--vxl2real)
[`--vxl3`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--vxl3real)
[[`--projout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projoutstring)]
[[`--volin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--volin_pluginstring)]
[[`--sparse_data`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--sparse_data)]
[[`--rescan`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--rescan)]
[[`--imin_regex`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_regexstring)]
[[`--imin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--volin_pluginstring)]
[[`--imin_plugin_params`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_plugin_paramsstring-advanced)]
[[`--imin_channel`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_channelstring)]<br>

##### [Step 1b: Import from XML descriptor](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import)
`terastitcher --import`
[`--projin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projinstring)
[[`--sparse_data`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--sparse_data)]
[[`--rescan`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--rescan)]
[[`--imin_regex`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_regexstring)]
[[`--imin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_pluginstring)]
[[`--imin_plugin_params`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_plugin_paramsstring-advanced)]
[[`--imin_channel`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_channelstring)]<br>

##### [Step 2: Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align)
`terastitcher --displcompute `
[`--projin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projinstring)
[[`--projout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projoutstring)]
[[`--subvoldim`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--subvoldiminteger)]
[[`--R0`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--r0integer)]
[[`--R1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--r1integer)]
[[`--C0`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--c0integer)]
[[`--C1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--c1integer)]
[[`--D0`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--d0integer)]
[[`--D1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--d1integer)]
[[`--oV`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ovinteger-advanced)]
[[`--oH`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ohinteger-advanced)]
[[`--sV`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--svinteger-advanced)]
[[`--sH`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--shinteger-advanced)]
[[`--sD`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--sdinteger-advanced)]
[[`--restoreSPIM`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--restorespim-advanced)]
[[`--restoredir`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--restoredirstring-advanced)]
[[`--algorithm`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--algorithmstring-advanced)]
[[`--imin_channel`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_channelstring)]
<br>

##### [Step 3: Project displacements](https://github.com/abria/TeraStitcher/wiki/Step-3:-Project)
`terastitcher --displproj`
[`--projin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projinstring)
[[`--projout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projoutstring)]
<br>

##### [Step 4: Threshold displacements](https://github.com/abria/TeraStitcher/wiki/Step-4:-Threshold)
`terastitcher --displthres`
[`--projin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projinstring)
[[`--projout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projoutstring)]
[[`--threshold`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--thresholdreal)]
<br>

##### [Step 5: Place tiles](https://github.com/abria/TeraStitcher/wiki/Step-5:-Place)
`terastitcher --placetiles`
[`--projin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projinstring)
[[`--projout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projoutstring)]
[[`--algorithm`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--algorithmstring-advanced)]
<br>

##### [Step 6: Merge tiles](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge)
`terastitcher --merge`
[`--projin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projinstring)
[`--volout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--voloutstring)
[[`--volout_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--volout_pluginstring)]
[[`--resolutions`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--resolutionsstring)]
[[`--slicewidth`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--slicewidthinteger)]
[[`--sliceheight`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--sliceheightinteger)]
[[`--slicedepth`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--slicedepthinteger)]
[[`--imin_channel`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_channelstring)]
[[`--imin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_pluginstring)]
[[`--imin_plugin_params`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_plugin_paramsstring-advanced)]
[[`--imout_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imout_pluginstring)]
[[`--imout_plugin_params`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imout_plugin_paramsstring-advanced)]
[[`--imout_format`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imout_formatstring)]
[[`--imout_depth`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imout_depthstring)]
[[`--stitchablesonly`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--stitchablesonly-advanced)]
[[`--R0`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--r0integer)]
[[`--R1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--r1integer)]
[[`--C0`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--c0integer)]
[[`--C1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--c1integer)]
[[`--D0`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--d0integer)]
[[`--D1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--d1integer)]
[[`--oV`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ovinteger-advanced)]
[[`--oH`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ohinteger-advanced)]
[[`--sV`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--svinteger-advanced)]
[[`--sH`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--shinteger-advanced)]
[[`--sD`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--sdinteger-advanced)]
[[`--restoreSPIM`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--restorespim-advanced)]
[[`--restoredir`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--restoredirstring-advanced)]
[[`--algorithm`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--algorithmstring-advanced)]
<br>


___
### <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon-GUI.png"  width="25"> Graphical User Interface (GUI)
<a href="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/scheme-gui-pipeline.png" target="_blank"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/scheme-gui-pipeline-lowres.png"></a>
___
### <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon-basic-inputs.png"  width="25"> Basic user inputs
Here follows a detailed list of TeraStitcher's _basic_ command-line and GUI inputs. For more advanced options, see [Advanced user inputs](https://github.com/abria/TeraStitcher/wiki/User-Interface#advanced-user-inputs). 
___
##### `--volin=<string>`
> In the GUI: `Volume/XML path:` field in the "Importing" tab. 

Directory path where the volume is stored.

___
##### `--volin_plugin=<string>`
> In the GUI: `--- Volume format ---` pull-down list in the "Importing" tab. 

Plugin that manages the input [volume format](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats). Available plugins are:
* `TiledXY|2Dseries`
* `TiledXY|3Dseries`

Default is `TiledXY|2Dseries`.
___
##### `--volout=<string>`
> In the GUI: `Save to:` field in the "Merging" tab. 

Directory path where to save the stitched volume.
___
##### `--volout_plugin=<string>`
> In the GUI: `--- Volume format ---` pull-down list in the "Merging" tab. 

Plugin that manages the output [volume format](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats). Available plugins are:
* `TiledXY|2Dseries`
* `TiledXY|3Dseries`

Default is `TiledXY|2Dseries`.
___
##### `--projin=<string>`
> In the GUI: `Volume/XML path:` field in the "Importing" tab. 

File path of the XML descriptor to be loaded.
___
##### `--projout=<string>`
> In the GUI: `Save to:` field in the "Merging" tab. 

File path of the XML descriptor to be saved.

By default, it is automatically named like the step being executed (e.g. `xml_import.xml`, `xml_displcomp.xml`, `xml_displproj.xml`, `xml_displthres.xml`, `xml_merging.xml`) and saved in the volume root folder.
___
##### `--ref1=<string>`
> In the GUI: `--- first axis ---` pull-down list in the "Importing" tab. 

First axis of the used [reference system](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#two-level-hierarchy-of-folders). Supported values are:

* `Y` or `V` or `1` for the vertical axis 
* `X` or `H` or `2` for the horizontal axis
* `Z` or `D` or `3` for the depth axis

Use the '-' prefix for inverted axis (e.g. `-X`)
___
##### `--ref2=<string>`
> In the GUI: `--- second axis ---` pull-down list in the "Importing" tab. 

Second axis of the used [reference system](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#two-level-hierarchy-of-folders) (see [`--ref1`](https://github.com/abria/TeraStitcher/wiki/Command-line-interface#--ref1string))
___
##### `--ref3=<string>`
> In the GUI: `--- third axis ---` pull-down list in the "Importing" tab. 

Third axis of the used [reference system](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#two-level-hierarchy-of-folders) (see [`--ref1`](https://github.com/abria/TeraStitcher/wiki/Command-line-interface#--ref1string))
___
##### `--vxl1=<real>`
> In the GUI: `voxel` field in the "Importing" tab. 

Voxel size along first axis (in microns*).

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> *You can use your own scale provided that you scale accordingly also folder and file names (see [Two-level hierarchy of folders](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#two-level-hierarchy-of-folders)).

___
##### `--vxl2=<real>`
> In the GUI: `voxel` field in the "Importing" tab. 

Voxel size along second axis (in microns*).
___
##### `--vxl3=<real>`
> In the GUI: `voxel` field in the "Importing" tab. 

Voxel size along third axis (in microns*).
___
##### `--R0=<integer>`
> In the GUI: `Data subset selection (rows)` field in the "Aligning" and "Merging" tabs. 

Data subset selector along `Y` axis. Only tile rows in `[R0,R1]` will be processed. 

By default, all tile rows are processed. 
___
##### `--R1=<integer>`
> In the GUI: `Data subset selection (rows)` field in the "Aligning" and "Merging" tabs. 

Data subset selector along `Y` axis. Only tile rows in `[R0,R1]` will be processed. 

By default, all tile rows are processed. 
___
##### `--C0=<integer>`
> In the GUI: `Data subset selection (cols)` field in the "Aligning" and "Merging" tabs. 

Data subset selector along `X` axis. Only tile columns in `[C0,C1]` will be processed. 

By default, all tile columns are processed. 
___
##### `--C1=<integer>`
> In the GUI: `Data subset selection (cols)` field in the "Aligning" and "Merging" tabs. 

Data subset selector along `X` axis. Only tile columns in `[C0,C1]` will be processed. 

By default, all tile columns are processed. 
___
##### `--D0=<integer>`
> In the GUI: `Data subset selection (slices)` field in the "Aligning" and "Merging" tabs. 

Data subset selector along `Z` axis. Only slices in `[D0,D1]` will be processed. 

By default, all slices are processed. 
___
##### `--D1=<integer>`
> In the GUI: `Data subset selection (slices)` field in the "Aligning" and "Merging" tabs. 

Data subset selector along `Z` axis. Only slices in `[D0,D1]` will be processed. 

By default, all slices are processed. 
___
##### `--subvoldim=<integer>`
> In the GUI: `Number of slices per layer` field in the "Aligning" tab. 

Layer thickness along `Z` axis when the volume is processed layer by layer. See [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step.

Default is `100` slices per layer.
___
##### `--threshold=<real>`
> In the GUI: `Reliability threshold` field in the "Thresholding" tab. 

Reliability threshold applied to the computed displacements to select the most reliable ones. Values are in `[0,1]` where `0` means _unreliable_ and `1` means _reliable_. See [Threshold](https://github.com/abria/TeraStitcher/wiki/Step-4:-Threshold) step.

Default is `0.7`.
___
##### `--slicewidth=<integer>`
> In the GUI: `width` field in the "Merging" tab. 

Supposing the output image is saved in a tiled format, this is the width of output tiles. See [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step. 

Default is `-1`, that means that no tiling will be applied along axis `X`(`H`).
___
##### `--sliceheight=<integer>`
> In the GUI: `height` field in the "Merging" tab. 

Supposing the output image is saved in a tiled format, this is the height of output tiles. See [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step. 

Default is `-1`, that means that no tiling will be applied along axis `Y`(`V`).
___
##### `--slicedepth=<integer>`
> In the GUI: `width` field in the "Merging" tab. 

Supposing the output image is saved in a format supporting 3D-tiling, this is the dimension of tiles in `Z`(`D`). See [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step. 

Default is `-1`, that means that no tiling will be applied along axis `Z`(`D`).
___
##### `--resolutions=<string>`
> In the GUI: `Resolution` column in the "Merging" tab. 

Resolutions to be produced. Possible values are `[[i]...]` where `i = 0,..,10` and `2^i` is the subsampling factor. See [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step. 

Default is `0`, that means that only the highest resolution (subsampling factor `2^0=1`) will be produced.
___
##### `--sparse_data`
> In the GUI: `Sparse data` checkbox in the "Importing" tab.  

If activated, this option allows to import sparse data organizations, i.e. with empty or incomplete tiles. See [Import](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import) step. 
___
##### `--rescan`
> In the GUI: `(Re)-scan all files` checkbox in the "Importing" tab.  

If activated, TeraStitcher will rescan all acquisition files according to the given user inputs. See [Import](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import) step. 
___
##### `--imin_regex=<string>`
> In the GUI: `Image name regex` field in the "Importing" tab.  

Regular expression to be applied on image file names in the import phase. Files not matching with the given regular expression will be ignored. See [Import](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import) step. 

By default, all files found by TeraStitcher within the volume folders are imported as images.
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> This parameter is ignored when [importing from an XML descriptor](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import#import-from-xml-descriptor) containing nonempty [`IMG_REGEX`](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats#img_regex) attributes.

___
##### `--imin_channel=<string>`
> In the GUI: `Channel selection` field in the "Aligning" and "Merging" tabs.  

The channel(s) to be selected in input. Allowed values are `all`,`R`,`G`, and `B`. 

Default is `all`: image RGB components will be mapped to grayscale. 
___
##### `--pluginsinfo`
> not available in the GUI.  

Displays the list of available I/O plugins and accepted parameters.
___
##### `--imin_plugin=<string>`
> In the GUI: `--- I/O plugin ---` pull-down list in the "Importing" tab.  

Plugin that manages the input image format. See [Built-in I/O plugins](https://github.com/abria/TeraStitcher/wiki/Built-in-Input%5COutput-plugins) for the list of available I/O plugins.

Default is `auto`: the plugin will be automatically chosen. 
___
##### `--imout_plugin=<string>`
> In the GUI: `--- I/O plugin ---` pull-down list in the "Merging" tab.  

Plugin that manages the output image format. Use [`terastitcher --pluginsinfo`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--pluginsinfo) to obtain the list of available I/O plugins and accepted parameters.

Default is `auto`: the plugin will be automatically chosen. 
___
##### `--imout_format=<string>`
> In the GUI: `format` pull-down list in the "Merging" tab.  

Output image format extension.

Default is `tif`.
___
##### `--imout_depth=<string>`
> In the GUI: `format` pull-down list in the "Merging" tab.  

Output image bits per pixel.

Default is `8`.

___
### <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/icon-advanced.png"  width="25"> Advanced user inputs
Here follows a detailed list of TeraStitcher's _advanced_ command-line and GUI inputs. These are meant for advanced use and therefore should be ignored by basic users. In the GUI, these inputs are hidden by default and become visible in `Advanced mode` (menu "`Options`" -> "`Mode`" -> "`Advanced`").
___
##### `--oV=<integer>` (advanced)
> In the GUI: `Overlap` field in the "Aligning" tab. 

Estimated overlap (in pixels) along axis `V`(`Y`) between two adjacent tiles. The higher the overlap, the more memory is used. See [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step.

Default is automatically computed using nominal stage coordinates.
___
##### `--oH=<integer>` (advanced)
> In the GUI: `Overlap` field in the "Aligning" tab. 

Estimated overlap (in pixels) along axis `H`(`X`) between two adjacent tiles. The higher the overlap, the more memory is used. See [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step.

Default is automatically computed using nominal stage coordinates.
___
##### `--sV=<integer>` (advanced)
> In the GUI: `Search Region` field in the "Aligning" tab. 

Radius of search (in pixels) for displacements computation along axis `V`(`Y`) . The higher the radius, the more computation is done. See [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step.

Default is `25` pixels.
___
##### `--sH=<integer>` (advanced)
> In the GUI: `Search Region` field in the "Aligning" tab. 

Radius of search (in pixels) for displacements computation along axis `H`(`X`) . The higher the radius, the more computation is done. See [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step.

Default is `25` pixels.
___
##### `--sD=<integer>` (advanced)
> In the GUI: `Search Region` field in the "Aligning" tab. 

Radius of search (in pixels) for displacements computation along axis `D`(`Z`) . The higher the radius, the more computation is done. See [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step.

Default is `25` pixels.
___
##### `--stitchablesonly` (advanced)
> In the GUI: `stitchables only` checkbox in the "Merging" tab. 

If activated, nonstitchables tiles will be excluded from merging phase. See [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step. 
___
##### `--restoreSPIM` (advanced)
> In the GUI: `Remove SPIM artifacts` pull-down list in the "Merging" tab. 

If activated, SPIM zebrated patterns will be removed from the output image. See [Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step. 
___
##### `--restoredir=<string>` (advanced)
> In the GUI: `Remove SPIM artifacts` pull-down list in the "Merging" tab. 

Direction of SPIM artifacts removal (see [--ref1](https://github.com/abria/TeraStitcher/wiki/Command-line-interface#--ref1string)).
___
##### `--exectimes` (advanced)
> not available in the GUI. 

If activated, per-step execution times will be saved in a text file stored in the volume directory.
___
##### `--exectimesfile=<string>` (advanced)
> not available in the GUI. 

Output filename (see [`--exectimes`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--exectimes-advanced)).
___
##### `--noprogressbar` (advanced)
> not available in the GUI. 

If activated, no progress bar will be shown during processing.
___
##### `--imin_plugin_params=<string>` (advanced)
> not available in the GUI. 

A series of parameters "`param1=val,param2=val,...`" to configure [`--imin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_pluginstring). Use [`terastitcher --pluginsinfo`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--pluginsinfo) to obtain the list of available I/O plugins and accepted parameters.
___
##### `--imout_plugin_params=<string>` (advanced)
> not available in the GUI. 

A series of parameters "`param1=val,param2=val,...`" to configure [`--imout_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imout_pluginstring). Use [`terastitcher --pluginsinfo`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--pluginsinfo) to obtain the list of available I/O plugins and accepted parameters.
___
##### `--algorithm=<string>` (advanced)
> In the GUI: `algorithm` field in the "Aligning" and "Placing" tabs and `blending` field in the "Merging" tab.

Forces the use of the given algorithm(s) instead of the default ones. Supported values are:
* `MIPNCC` for *MIP Normalized Cross-Correlation* ([Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step)
* `PC` for *Phase Correlation* ([Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step)
* `MST` for *Minimum Spanning Tree* ([Place](https://github.com/abria/TeraStitcher/wiki/Step-5:-Place) step)
* `SCAN_V` for *Scan along vertical axis* ([Place](https://github.com/abria/TeraStitcher/wiki/Step-5:-Place) step)
* `SCAN_H` for *Scan along horizontal axis* ([Place](https://github.com/abria/TeraStitcher/wiki/Step-5:-Place) step)
* `NO_BLEND` for *No blending* ([Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step)
* `SIN_BLEND` for *Sinusoidal blending* ([Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step)
* `STACK_MARGIN` for *Show stack margin* ([Merge](https://github.com/abria/TeraStitcher/wiki/Step-6:-Merge) step)

___
##### `--libtiff_uncompress` (advanced)
> not available in the GUI. 

Disable libtiff compression when generating output images (enabled by default).
___
##### `--libtiff_rowsperstrip` (advanced)
> not available in the GUI. 

Configure libtiff to pack `n` rows per strip when compression is enabled (default: 1 row per strip).