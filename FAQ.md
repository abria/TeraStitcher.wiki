Questions are still being actively added to the list. If you have more questions to ask, or if you want to share your experience in dealing with your problems, please open a new thread in the [Issue](https://github.com/abria/TeraStitcher/issues) section or, alternatively, send an e-mail to a.bria@unicas.it or g.iannello@unicampus.it.

___

* [CMake error: OpenCV not found when generating makefiles with CMake](https://github.com/abria/TeraStitcher/wiki/FAQ#cmake-error-opencv-not-found-when-generating-makefiles-with-cmake)
* [Runtime error: cannot find OpenCV shared libraries (`.so`, `.dylib` or `.dll`)](https://github.com/abria/TeraStitcher/wiki/FAQ#runtime-error-cannot-find-opencv-shared-libraries-so-dylib-or-dll)
* [Which data formats are supported?](https://github.com/abria/TeraStitcher/wiki/FAQ#which-data-formats-are-supported)

___
####CMake error: OpenCV not found when generating makefiles with CMake

Be sure that you have OpenCV >= 2.2.0 installed on your system download [here](http://opencv.org/downloads.html), included its sources and CMakefiles. If the error still persists, you should manually assign to the `OpenCV_DIR `entry the absolute path of the folder where `OpenCVConfig.cmake` is located (usually, `<where is OpenCV>/build`).
___
####Runtime error: cannot find OpenCV shared libraries (`.so`, `.dylib` or `.dll`)

TeraStitcher needs the OpenCV shared libraries to be located in a path known by the O.S. If you are installing the binary version of TeraStitcher, please follow the instructions provided in the "readme" or "install" files. If you get this error after compiling the source codes, you need to add the `<where is OpenCV>/<your architecture>/bin` directory of OpenCV to your system (or library) path environment variable.
___
####Which data formats are supported?

!TeraStitcher supports many image formats (BMP, DIB, JPEG, JPG, JPE, PNG, PBM, PGM, PPM, SR, RAS, TIFF, TIF). The only assumption we require is that each stack should be stored into a folder containing its slices into separate image files and that stacks should be arranged according to a bidimensional grid. For further information, please refer to the <a href="http://code.google.com/p/terastitcher/wiki/SupportedFormats">Supported formats</a> page.
___