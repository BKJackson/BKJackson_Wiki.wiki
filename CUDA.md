Cuda Indexing 

![cuda indexing illustration](https://github.com/BKJackson/BKJackson_Wiki/blob/master/cuda_indexing.png)


## Compiling CUDA code (some-CUDA.cu)  
```
nvcc -arch=sm_70 -o out some-CUDA.cu -run  
```  
[Docs on the -arch flag](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#options-for-steering-gpu-code-generation)  
[GPU feature list for the -arch flag](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#gpu-feature-list)  



Articles  
[An Even Easier Introduction to CUDA](https://developer.nvidia.com/blog/even-easier-introduction-cuda/) 2017  