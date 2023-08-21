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

## Parallelizing a loop in CUDA  
```
#include <stdio.h>

__global__ void loop()
{
    printf("This is iteration number %d %d\n", blockIdx.x, threadIdx.x);
}

int main()
{
  /* Loop over 2 blocks with 10 threads each */

  loop<<<2, 10>>>();
  cudaDeviceSynchronize();
}

```


## Allocating Memory to be accessed on the GPU and the CPU  
```
// CPU-only

int N = 2<<20;
size_t size = N * sizeof(int);

int *a;
a = (int *)malloc(size);

// Use `a` in CPU-only program.

free(a);
// Accelerated

int N = 2<<20;
size_t size = N * sizeof(int);

int *a;
// Note the address of `a` is passed as first argument.
cudaMallocManaged(&a, size);

// Use `a` on the CPU and/or on any GPU in the accelerated system.

cudaFree(a);
```  

## Using a grid-stride loop for datasets Larger than the GPU Grid  
```
__global__ void kernel(int *a, int N)
{
  int indexWithinTheGrid = threadIdx.x + blockIdx.x * blockDim.x;
  int gridStride = gridDim.x * blockDim.x;

  for (int i = indexWithinTheGrid; i < N; i += gridStride)
  {
    // do work on a[i];
  }
}  
```    


# References  
[CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)  
[CUDA GPU Device Properties docs](https://docs.nvidia.com/cuda/cuda-runtime-api/structcudaDeviceProp.html) - for programmatically querying GPU device properties  

# Articles  
[An Even Easier Introduction to CUDA](https://developer.nvidia.com/blog/even-easier-introduction-cuda/) 2017  