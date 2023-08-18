Cuda Indexing 

![cuda indexing illustration](https://github.com/BKJackson/BKJackson_Wiki/blob/master/cuda_indexing.png)


## Launching parallel kernels on a GPU with CUDA  
```
GPUkernelfunction<<<blocknum, threadnum>>>()
```


<iframe src="https://view.officeapps.live.com/op/view.aspx?src=https://github.com/BKJackson/BKJackson_Wiki/blob/master/AC_CUDA_C_2.pptx" width="800px" height="500px" frameborder="0"></iframe>


## Compiling CUDA code (some-CUDA.cu)  
```
nvcc -arch=sm_70 -o out some-CUDA.cu -run  
```  
[Docs on the -arch flag](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#options-for-steering-gpu-code-generation)  
[GPU feature list for the -arch flag](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#gpu-feature-list)  



Articles  
[An Even Easier Introduction to CUDA](https://developer.nvidia.com/blog/even-easier-introduction-cuda/) 2017  