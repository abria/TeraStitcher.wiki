## TeraStitcher-installer (with GUI)
An installer that ships everything needed (executables, dependent libraries, license, etc.). To install, just run the installer and follow the instructions.

Platform | O.S.| File                                 
------------- | ------------- | ------------- 
`x64`| `Windows 7`+ | [TeraStitcher-Qt5-1.10.16-win64.exe](https://www.dropbox.com/s/70m8p81q3o159xf/TeraStitcher-Qt5-standalone-1.10.16-win64.exe?dl=1)
`x86_64`| `Linux Redhat`<br>`Linux Fedora`<br>`Linux Ubuntu`<br>`Linux CentOS` | [TeraStitcher-Qt4-1.10.16-Linux.sh](https://www.dropbox.com/s/n8mwsdkm9s9oh1o/TeraStitcher-Qt4-standalone-1.10.16-Linux.sh?dl=1)
`x86_64`| `MacOS X 10.6`+| [TeraStitcher-Qt5-1.10.16-Darwin.dmg](https://www.dropbox.com/s/4kb8nmxl8gk0sr9/TeraStitcher-Qt5-standalone-1.10.16-Darwin.dmg?dl=1)

***

## TeraStitcher-portable (no GUI / only command-line tools)
Portable executables (include both TeraStitcher and [TeraConverter](https://github.com/abria/TeraStitcher/wiki/TeraConverter)): you can run them from any device w/o dependencies.

Platform | O.S.| File                                 
------------- | ------------- | ------------- 
`x64`| `Windows 7`+ | [TeraStitcher-portable-1.10.16-win64.zip](https://www.dropbox.com/sh/sifu33u8djq9tlr/AAApxvI6X079gUla9VUPNitka?dl=1)
`x86_64`| `Linux Redhat`<br>`Linux Fedora`<br>`Linux Ubuntu`<br>`Linux CentOS` | [TeraStitcher-portable-1.10.16-Linux.zip](https://www.dropbox.com/sh/jx6bvuuy0n8g2rq/AABTIKaDdfsk3HTXW9TjTN4da?dl=1)
`x86_64`| `MacOS X 10.6`+| [TeraStitcher-portable-1.10.16-Darwin.zip](https://www.dropbox.com/sh/8w2ry0wva9vrt0p/AABlThe73PcBIwZq1vAS64pya?dl=1)

***

### TeraStitcher-Vaa3D-plugin (<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> _deprecated_)

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> This is a _deprecated_ project. We still provide these (old) binaries for users interested to use TeraStitcher from within Vaa3D as described in our [Nature Protocols paper](http://www.nature.com/nprot/journal/v9/n1/full/nprot.2014.011.html). However, we _strongly_ encourage to download and use **TeraStitcher-standalone** instead, which has the same GUI and workflow as the (old) Vaa3D plugin, but includes the most recent bug fixes and improvements.

To install and launch the plugin:
* download and install the latest Vaa3D build from [www.vaa3d.org](www.vaa3d.org)
* from the Vaa3D installation folder, go to `bin/plugins/image_stitching/terastitcher`
* replace the `.dll`/`.so`/`.dylib` file with the one provided from the following list
* launch Vaa3D and click on `Plug-In`>`image_stitching`>`terastitcher`>`TeraStitcher`

Platform | O.S.| File                                 
------------- | ------------- | ------------- 
`x64`| `Windows 7`+ | [terastitcherplugin-1.9.3.dll](https://www.dropbox.com/s/lp1ig4b2hzor1ww/terastitcherplugin.dll?dl=1)
`x86_64`| `Linux Redhat`<br>`Linux Fedora`<br>`Linux Ubuntu`<br>`Linux CentOS` | [libterastitcherplugin-1.9.3.so](https://www.dropbox.com/s/3j2e0aj6gq83hhc/libterastitcherplugin.so?dl=1)
`x86_64`| `MacOS X 10.*`| release not planned yet

___