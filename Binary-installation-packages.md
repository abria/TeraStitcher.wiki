### TeraStitcher-standalone v1.9.70 (includes GUI)
To install, just run the installer and follow the instructions.

Platform | O.S.| File                                 
------------- | ------------- | ------------- 
`x64`| `Windows 7`+ | [TeraStitcher-Qt5-standalone-1.9.70-win64.exe](https://www.dropbox.com/s/mrilrh71mv70kum/TeraStitcher-Qt5-standalone-1.9.70-win64.exe?dl=1)
`x86_64`| `Linux Redhat`<br>`Linux Fedora`<br>`Linux Ubuntu`<br>`Linux CentOS` | [TeraStitcher-Qt4-standalone-1.9.70-Linux.sh](https://www.dropbox.com/s/4t0wrrsxy06dlz2/TeraStitcher-Qt4-standalone-1.9.70-Linux.sh?dl=1)
`x86_64`| `MacOS X 10.6`+| [TeraStitcher-Qt5-standalone-1.9.70-Darwin.dmg](https://www.dropbox.com/s/sutr7chridbyzv1/TeraStitcher-Qt5-standalone-1.9.70-Darwin.dmg?dl=1)

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> If you are only interested to the command line version that **does not** depend on external dependencies (such as Qt shared libraries) you can download the executables directly from [this link](https://www.dropbox.com/sh/n8gcmmqrpyvx526/AAAilGzGxkLt2n_qM5_wCIUBa?dl=0). These executables are meant for 'drag-and-drop'. Wherever you move them (including another computer running the same O.S.) they will work.


***
### TeraStitcher-Vaa3D-plugin v1.9.3 (<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> _deprecated_)

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> This is a _deprecated_ project. We still provide these (old) binaries for users interested to use TeraStitcher from within Vaa3D as described in our [Nature Protocols paper](http://www.nature.com/nprot/journal/v9/n1/full/nprot.2014.011.html). However, we _strongly_ encourage to download and use **TeraStitcher-standalone** instead, which has the same GUI and workflow as the (old) Vaa3D plugin, but includes the most recent bug fixes and improvements.

To install and launch the plugin:
* download and install the latest Vaa3D build from [www.vaa3d.org](www.vaa3d.org)
* from the Vaa3D installation folder, go to `bin/plugins/image_stitching/terastitcher`
* replace the `.dll`/`.so`/`.dylib` file with the one provided from the following list
* launch Vaa3D and click on `Plug-In`>`image_stitching`>`terastitcher`>`TeraStitcher`

Platform | O.S.| File                                 
------------- | ------------- | ------------- 
`x64`| `Windows 7`+ | [terastitcherplugin.dll](https://www.dropbox.com/s/lp1ig4b2hzor1ww/terastitcherplugin.dll?dl=1)
`x86_64`| `Linux Redhat`<br>`Linux Fedora`<br>`Linux Ubuntu`<br>`Linux CentOS` | [libterastitcherplugin.so](https://www.dropbox.com/s/3j2e0aj6gq83hhc/libterastitcherplugin.so?dl=1)
`x86_64`| `MacOS X 10.*`| release not planned yet

___