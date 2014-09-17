###Parameters
___
##### `--volin=<string>`
Directory path where the volume is stored.
___
##### `volin_plugin=<string>`
Plugin that manages the input [volume format](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats). Available plugins are:
* `TiledXY|2Dseries`
* `TiledXY|3Dseries`

Default is `TiledXY|2Dseries`.
___
##### `--volout=<string>`
Directory path where to save the stitched volume.
___
##### `volout_plugin=<string>`
Plugin that manages the output [volume format](https://github.com/abria/TeraStitcher/wiki/Supported-volume-formats). Available plugins are:
* `TiledXY|2Dseries`
* `TiledXY|3Dseries`

Default is `TiledXY|2Dseries`.
___
##### `--projin=<string>`
File path of the XML descriptor to be loaded.
___
##### `--projout=<string>`
File path of the XML descriptor to be saved.
___
##### `--ref1=<string>`
First axis of the used reference system. Supported values are:

* `Y` or `1` for the vertical axis 
* `X` or `2` for the horizontal axis
* `Z` or `3` for the depth axis.

Use the '-' prefix for inverted axis (e.g. '-X')
___
##### `--ref2=<string>`
Second axis of the used reference system (see [`--ref1`](https://github.com/abria/TeraStitcher/wiki/Command-line-interface#--ref1string))
___
##### `--ref3=<string>`
Third axis of the used reference system (see [`--ref1`](https://github.com/abria/TeraStitcher/wiki/Command-line-interface#--ref1string))
___
##### `--vxl1=<real>`
Voxel dimension along first axis (in microns).
___
##### `--vxl2=<real>`
Voxel dimension along second axis (in microns).
___
##### `--vxl3=<real>`
Voxel dimension along third axis (in microns).