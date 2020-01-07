## TeraStitcher-installer (GUI version)
To install, just run the installer and follow the instructions.
> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> This version is aligned with the source repository, thus it is limited to version up to 1.10.*.

Platform | O.S.| File                                 
------------- | ------------- | ------------- 
`x64`| `Windows 7`+ | [TeraStitcher-Qt5-1.10.18-win64.exe](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/EZ1WfXU1cr1CjU15uMWh2UABsTZVaqIgrlqvPLWk4b52OA?e=qpDf5Q)
`x86_64`| `Linux Redhat`<br>`Linux Fedora`<br>`Linux Ubuntu`<br>`Linux CentOS` | [TeraStitcher-Qt4-1.10.18-Linux.sh](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/EaKMYDBGLNVPn9ueYJ_BnssB-g0DCJpSVe9hm2jBZqfGsw?e=taML1q)
`x86_64`| `MacOS X 10.6`+| [TeraStitcher-Qt5-1.10.18-Darwin.dmg](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/EVZTCEw4XotJrPRorDoQ72oB6UjkosBnBP2a9SHCt8j9LQ?e=s5ZSzs)

***

## TeraStitcher-portable (command-line version)
Portable executables (include both TeraStitcher and [TeraConverter](https://github.com/abria/TeraStitcher/wiki/TeraConverter)): you can run them from any device w/o dependencies.

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> These executables include the CUDA implementation of the [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step and other improvements not present in the source code repository, which is only maintained up to version 1.10.*. Thus, the version of these executables is ahead of the version of the GUI installer.

Platform | O.S.| File                                 
------------- | ------------- | ------------- 
`x64`| `Windows 7`+<br>(does not include<br>CUDA code) | [TeraStitcher-portable-1.11.10-win64.zip](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/EbNl1bISJ0tNmJyeXfSKf10BNjNr3MvNb-7x5CmJFH-WFA?e=W76bih)
`x86_64`| `Linux Redhat`<br>`Linux Fedora`<br>`Linux Ubuntu`<br>`Linux CentOS` | [TeraStitcher-portable-1.11.10-Linux.tar.gz](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/EeLssdv2skFBujhkk1OGkhsB_u5Lm4LwASh9EGFRKuEPEA?e=gOBnIM)
`x86_64`| `MacOS X 10.6`+| [TeraStitcher-portable-1.11.10-Darwin.zip](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/EY2NoIliw51Elu7vuTTeFlgB_6Cz3Y-DAbgbXkVOcT5g-Q?e=GXrgH8)

***

## TeraStitcher-portable with support for Bioformats (command-line version)
Portable executables that can read files using the Bioformats package (include both TeraStitcher and [TeraConverter](https://github.com/abria/TeraStitcher/wiki/TeraConverter)): you can run them from any device w/o dependencies except that you need JRE installed. More information can be found in the [TeraTools Documentation](https://unicampus365-my.sharepoint.com/:b:/g/personal/g_iannello_unicampus_it/EYT9KbapjBdGvTAD2_MdbKgB5gY_h9rlvHzqp6mUNqVhIw?e=s8GrFC).

> <img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/warning.gif" width="20" height="20"> These executables include the CUDA implementation of the [Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step and other improvements not present in the source code repository, which is only maintained up to version 1.10.*. Thus, the version of these executables is ahead of the version of the GUI installer.

Platform | O.S.| File                                 
------------- | ------------- | ------------- 
`x64`| `Windows 7`+<br>(does not include<br>CUDA code) | [TeraStitcher-portable-1.11.10-with-BF-win64.zip](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/EWYZPWLzECZHn51BrcQLae4BG7YVanO_Z1E7B6-PEXva_g?e=ZW08Cu)
`x86_64`| `Linux Redhat`<br>`Linux Fedora`<br>`Linux Ubuntu`<br>`Linux CentOS` | [TeraStitcher-portable-1.11.10-with-BF-Linux.tar.gz](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/EeOijoWwL9xBheoGjty4KU4BlsV_x1iJk7hJTc38OFwWsg?e=Kjbfr4)
`x86_64`| `MacOS X 10.6`+| [TeraStitcher-portable-1.11.10-with-BF-Darwin.zip](https://unicampus365-my.sharepoint.com/:u:/g/personal/g_iannello_unicampus_it/EVqg847IRWZMuUnVJmkSAqYBXbNIYIvbCNIiRfpnWl6s7Q?e=zOX5yD)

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