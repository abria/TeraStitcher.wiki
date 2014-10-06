In the _Align_ step, TeraStitcher computes a series of displacements for each pair of adjacent tiles. The algorithm used by default is called `MIP-NCC` and it is based on the [Normalized Cross-Correlation](https://www.google.it/url?sa=t&rct=j&q=&esrc=s&source=web&cd=9&cad=rja&uact=8&ved=0CFMQFjAI&url=http%3A%2F%2Fwww.scribblethink.org%2FWork%2FnvisionInterface%2Fnip.ps.gz&ei=TKEyVIzXE9CV7Ab0nYHIBw&usg=AFQjCNGas-UTD6gAw4VfAOrhpczSxJCkzw&sig2=7re7vIa56lpSYuuv0J3rDQ) applied on the three pairs of _Maximum Intensity Projections_ extracted from the pair of tiles to be aligned.

<img src="https://raw.githubusercontent.com/abria/TeraStitcher/gh-pages/images/scheme-align.png" width="100%">

####Prerequisites
asd