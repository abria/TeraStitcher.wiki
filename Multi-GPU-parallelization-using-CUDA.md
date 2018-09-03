Since version 1.11 of TeraStitcher, a CUDA implementation of the MIP-NCC alignment algorithm ([Align](https://github.com/abria/TeraStitcher/wiki/Step-2:-Align) step) has been included in the binary distribution. In order to execute the MIP-NCC alignment algorithm on NVIDIA accelerators, you must set the environment variable: 

`USECUDA_X_NCC=1`

Use `nvprof` to check if the GPU is actually used by TeraStitcher.

