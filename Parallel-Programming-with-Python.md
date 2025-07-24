
### Stanford Course on Parallel Computing   
[Stanford CS149 I Parallel Computing I 2023 I Lecture 18 - Hardware Specialization](https://www.youtube.com/watch?v=2tAb3EgyjNw)  


#### ipyparallel - IPython Parallel  
[Ipython Parallel Docs](https://ipyparallel.readthedocs.io/en/latest/index.html)  
[IPython's Task Database](https://ipyparallel.readthedocs.io/en/latest/db.html#ipython-s-task-database)    
[Ipyparallel Examples](https://ipyparallel.readthedocs.io/en/latest/demos.html)  


#### GPUs can be programmed
* CUDA (NVIDIA only)
  - Write C code that runs directly on the GPU
  - Higher-level APIs: cuBLAS,cuFFT, cuDNN, etc.
* OpenCL
  - Similar to CUDA, but runs on anything
  - Usually slower :(
* Udacity: [Intro to Parallel Programming](https://www.udacity.com/course/cs344)
  - For deep learning just use existing libraries  

Notes above from Li, Karpathy, and Johnson (2016) Lecture 11-92

#### NVIDIA CUDA
[NVIDIA CUDA Getting Started Guide for Mac OS X](http://docs.nvidia.com/cuda/cuda-getting-started-guide-for-mac-os-x/index.html#axzz44nkOB86k) Guide for installing CUDA development tools.    
[NVIDIA GeForce GT 750m Info Page](http://www.geforce.com/hardware/notebook-gpus/geforce-gt-750m)  
[CUDA Downloads Page](https://developer.nvidia.com/cuda-downloads)   
[CUDA Quick Start Guide](http://developer.download.nvidia.com/compute/cuda/7.5/Prod/docs/sidebar/CUDA_Quick_Start_Guide.pdf)  
[NVIDIA IndeX Plug-in for ParaView: Analyze and Visualize Large Volume Geophysics Datasets](https://blog.kitware.com/nvidia-index-plug-in-for-paraview-analyze-and-visualize-large-volume-datasets/)    
[Jetson TX1 - GIE GPU Inference Engine](https://devblogs.nvidia.com/parallelforall/inference-next-step-gpu-accelerated-deep-learning/)  For inference rather than training.    
[Getting Started with NVIDIA and Deep Learning](https://developer.nvidia.com/deep-learning-courses)  Beginner-level tutorials including Caffe, Theano, and Torch.  

#### Array Fire
[Array Fire Home](http://arrayfire.com) ArrayFire is a blazing fast software library for GPU computing. A few lines of code in ArrayFire can replace dozens of lines of raw GPU code.  