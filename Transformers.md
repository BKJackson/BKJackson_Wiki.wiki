## Notebook tutorials  
[Building a Transformer with PyTorch](https://www.datacamp.com/tutorial/building-a-transformer-with-py-torch) - DataCamp offers a [comprehensive guide](https://www.datacamp.com/tutorial/building-a-transformer-with-py-torch) on building a transformer model with PyTorch, which includes detailed explanations and code examples4.  
[Compact Vision Transformer with CIFAR10 data](https://colab.research.google.com/drive/1tmx_yibMPEgtRqQhHBlwek8hL-TN7LKq#scrollTo=eUf56UTX7U1n)   

## Transformers for time series  
[Timeseries classification with a Transformer model](https://keras.io/examples/timeseries/timeseries_classification_transformer/) - project idea: try tuning the hyperparameters to improve model classification performance Keras Tune or Optuna   

[Probabilistic Time Series Forecasting with 🤗 Transformers](https://huggingface.co/blog/time-series-transformers) - tutorial with code (Dec. 2022) Related: [GluonTS](https://ts.gluon.ai/stable/)  


## Making transformers faster, better 
[Transformers are RNNs:
Fast Autoregressive Transformers with Linear Attention](http://proceedings.mlr.press/v119/katharopoulos20a/katharopoulos20a.pdf) - published 2020     
Abstract: Transformers achieve remarkable performance in several tasks but due to their quadratic complexity, with respect to the input’s length, they are prohibitively slow for very long sequences. To address this limitation, we express the self-attention as a linear dot-product of kernel feature maps and make use of the associativity property of matrix products to reduce the complexity from O(N^2) to O(N), where N is the sequence length. We show that this formulation permits an iterative implementation that dramatically accelerates autoregressive transformers and reveals their relationship to recurrent neural networks. Our linear transformers achieve similar performance to vanilla transformers and they are up to 4000x faster on autoregressive prediction of very long sequences.  

[Transformer Engine](https://github.com/EleutherAI/TransformerEngine) - (Github) Transformer Engine (TE) is a library for accelerating Transformer models on NVIDIA GPUs, including using 8-bit floating point (FP8) precision on Hopper GPUs, to provide better performance with lower memory utilization in both training and inference.  

## Papers  
[Escaping the Big Data Paradigm with
Compact Transformers](https://arxiv.org/pdf/2104.05704.pdf) - Hassani et al., 2022  
[Deep Residual Learning for Image Recognition](https://3dvar.com/He2016Deep.pdf) - He et al, 2015, Microsoft Research  

## Articles  
[The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) - Alammar, J (2018) 
[Steps for Training Your Own Transformer Models](https://www.run.ai/guides/generative-ai/transformer-model) - Steps for Training Your Own Transformer Models   
[The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)  
[The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/)  

## Books with Code  
[Transformers for NLP and Computer Vision](https://github.com/Denis2054/Transformers-for-NLP-and-Computer-Vision-3rd-Edition?tab=readme-ov-file) - Denis Rothman   
[Fast.ai Book](https://github.com/fastai/fastbook) - Book published as Jupyter Notebooks  

## Courses  
[Practical Deep Learning for Coders - Fast.ai](https://course.fast.ai)  
[Fast.ai Course 2022 part 2](https://github.com/fastai/course22p2/tree/master) - autoencoders, diffusion, etc.  

## Videos  
[LLM Foundations](https://www.youtube.com/watch?v=MyFrMFab6bo&t=1s) - Sergey, May 11, 2023  

## Terms to know 
### Inductive Biases  
"Transformers lack some of the inductive biases inherent to CNNs, such as translation equivariance and locality, and therefore do not generalize well when trained on insufficient amounts of data." Dosoviskiy et al, 2020   

### Translation Equivariance  

### Locality  
