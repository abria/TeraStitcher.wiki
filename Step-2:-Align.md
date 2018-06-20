In the _Align_ step, TeraStitcher computes a series of displacements (one per layer: layers divide the volume along `Z`) for each pair of adjacent tiles. 

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/scheme-align.png" width="100%">

The algorithm used by default is called `MIP-NCC` and it is based on the [Normalized Cross-Correlation](https://www.google.it/url?sa=t&rct=j&q=&esrc=s&source=web&cd=9&cad=rja&uact=8&ved=0CFMQFjAI&url=http%3A%2F%2Fwww.scribblethink.org%2FWork%2FnvisionInterface%2Fnip.ps.gz&ei=TKEyVIzXE9CV7Ab0nYHIBw&usg=AFQjCNGas-UTD6gAw4VfAOrhpczSxJCkzw&sig2=7re7vIa56lpSYuuv0J3rDQ) applied on the three pairs of _Maximum Intensity Projections_ extracted from the pair of tiles to be aligned.

#### Prerequisites
* a volume that has been previously imported (see [Import](https://github.com/abria/TeraStitcher/wiki/Step-1:-Import) step) and the correspondent XML file descriptor produced.
* an installed [TeraStitcher I/O plugin](https://github.com/abria/TeraStitcher/wiki/Built-in-Input%5COutput-plugins) supporting your image file format. You can also [write your own I/O plugin](https://github.com/abria/TeraStitcher/wiki/Developer's-guide).

#### Inputs
* absolute path of the XML descriptor ([`--projin`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projinstring))

#### Other inputs (optional)
* output XML descriptor filepath ([`--projout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projoutstring))
* number of slices per layer ([`--subvoldim`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--subvoldiminteger))
* data subset selection ([`--R0`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--r0integer) [`--R1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--r1integer) [`--C0`] (https://github.com/abria/TeraStitcher/wiki/User-Interface#--c0integer) [`--C1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--c1integer) [`--D0`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--d0integer) [`--D1`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--d1integer))
* estimated tile overlap ([`--oV`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ovinteger-advanced) [`--oH`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--ohinteger-advanced))
* displacement search region ([`--sV`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--svinteger-advanced) [`--sH`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--shinteger-advanced) [`--sD`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--sdinteger-advanced))
* whether to compute images descriptors to enable subsequent SPIM artifacts removal ([`--restoreSPIM`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--restorespim-advanced) [`--restoredir`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--restoredirstring-advanced))
* algorithm ([`--algorithm`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--algorithmstring-advanced))
* image channel selection ([`--imin_channel`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--imin_channelstring))

#### Output
* XML descriptor saved at [`--projout`](https://github.com/abria/TeraStitcher/wiki/User-Interface#--projoutstring) containing a series of displacements for each pair of adjacent tiles.

#### Demo (command line)

    terastitcher --displcompute --projin="C:/volume/xml_import.xml" --subvoldim=100

#### Demo (GUI)
<a href="http://www.youtube.com/watch?feature=player_embedded&v=AXmvh3cDXpI
" target="_blank"><img src="http://img.youtube.com/vi/AXmvh3cDXpI/0.jpg" 
alt="Click to play" width="100%" /></a>