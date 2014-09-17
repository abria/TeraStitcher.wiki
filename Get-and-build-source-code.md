## TeraStitcher-standalone

####Prerequisites
* 64-bit operating system
* 64-bit C++ compiler
* [CMake](http://www.cmake.org/) (with GUI) installed on your system
* [OpenCV](http://opencv.org/) installed on your system (no need to compile it, just download the latest precompiled binary package)

####Step-by-step procedure
1. Clone the repository from the git shell to your designated `<source>` folder<br><br>
`$ git clone https://github.com/abria/TeraStitcher`<br><br>
or, alternatively, download the [TAR ball](https://github.com/abria/TeraStitcher/tarball/master) or [ZIP file](https://github.com/abria/TeraStitcher/zipball/master) and extract it to your designated `<source>` folder 

2. Launch CMake and set the source code directory to the `<source>` folder created in Step 1. Then, set your `<build>` folder where you want to place your C++ project and binaries (choose a folder different from `<source>`

3. Press "*Configure*" button and choose your desired project output (e.g. Unix Makefile, Visual Studio solution, Eclipse project) from the list.<br><br>
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> For Visual Studio projects, please choose a "Win64"-labeled entry to enable 64-bit compilation.

4. Press "*Finish*" button and CMake will check your configuration before your can generate the output project. Then, your screen should look like this (click to enlarge):<br><br>
<a href="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/cmake-screenshot-1.png" target="_blank"><img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/cmake-screenshot-1.png"></a><br><br>
From this screen, you can 
    * include/discard I/O plugins (which are automatically discovered from the `<source>/iomanager/plugins` folder)
    * indicate your OpenCV installation directory if it is not discovered automatically.<br><br>
<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> If you get an "*OpenCV not found*" error, you have to manually input the `<OpenCV installation dir>/build` directory in the `OpenCV_DIR` entry (just click on it)

5. Press "*Generate*" button and CMake will create your output C++ project in your `<build>` folder.

6. Build your generated project using your IDE (or MakeFile). Binaries will be generated in the `<build>/bin` folder.

___
## TeraStitcher-vaa3d
The TeraStitcher plugin for Vaa3D comes along with the [Vaa3D](www.vaa3d.org) source code distribution and thus is automatically compiled during the build process like all the other plugins. Please refer to the [Vaa3D Google Code website](https://code.google.com/p/vaa3d/) for instructions on how to get the code and build it.