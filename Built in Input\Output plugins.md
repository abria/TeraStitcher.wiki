TeraStitcher comes along with a set of image file format plugins that enable both 2D and 3D image I/O. Here follows a list of the built-in plugins.

>  <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> The following plugins can be selected using the user inputs [`--imin_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_pluginstring) and [`--imout_plugin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imout_pluginstring) for input and output, respectively. 


>  <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20"> Some plugins may need configuration parameters. You can input these by [`--imin_plugin_params`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_plugin_paramsstring-advanced) and [`--imout_plugin_params`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imout_plugin_paramsstring-advanced) for input and output, respectively.

####opencv2D
2D image-based I/O plugin that uses the [OpenCV](http://opencv.org/) library to read/write 2D image files.

Supported image format extentions are:
* `BMP`
* `DIB`
* `JPEG`
* `JPG`
* `JPE`
* `PNG`
* `PBM`
* `PGM`
* `PPM`
* `SR`
* `RAS`
* `TIFF`
* `TIF`

Accepted configuration parameters:
* none