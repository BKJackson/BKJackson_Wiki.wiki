#### 2026 Stanford CS 312: Deep Learning Alchemy   
[Course Homepage](https://deep-learning-alchemy.github.io)   


![Learning rate types](https://github.com/BKJackson/BKJackson_Wiki/blob/master/learningrate.png)  
[Source](https://www.youtube.com/watch?v=_JB0AO7QxSA&list=PL3FW7Lu3i5JvHM8ljYj-zLfQRF3EO8sYv&index=7)  



#### Autoencoders for dynamical physical models    
[Model reduction of dynamical systems on nonlinear manifolds using deep convolutional autoencoders
](https://arxiv.org/pdf/1812.08373.pdf) - Lee and Carlberg, 2019  
[Time-series machine-learning error models for approximate solutions to parameterized dynamical systems
](https://arxiv.org/pdf/1907.11822.pdf) - Parish and Carlberg, 2019  



#### Articles, Blogs, etc  
[A Recipe for Training Neural Networks](http://karpathy.github.io/2019/04/25/recipe/) - Andrej Karpathy, 4/25/2019.  "Once you make it here you’ll have all the ingredients for success: You have a deep understanding of the technology, the dataset and the problem, you’ve set up the entire training/evaluation infrastructure and achieved high confidence in its accuracy, and you’ve explored increasingly more complex models, gaining performance improvements in ways you’ve predicted each step of the way. You’re now ready to read a lot of papers, try a large number of experiments, and get your SOTA results. Good luck!"    
[How to build a simple Neural Network from scratch with Python](https://towardsdatascience.com/how-to-build-a-simple-neural-network-from-scratch-with-python-9f011896d2f3) - without using a framework    
[MIT Technology Review of Deep Learning (2013)](https://www.technologyreview.com/s/513696/deep-learning/) One of Ten Breakthrough Technologies.    
[Jeff Dean On Large-Scale Deep Learning At Google](http://highscalability.com/blog/2016/3/16/jeff-dean-on-large-scale-deep-learning-at-google.html)    
[Drum Sample Variational Autoencoder t-SNE Experiment](https://vimeo.com/155326793) (Video) This shows around 28k "drum samples", mostly one-shot hits, all less than 6 seconds, only the first second is analyzed. They come from a few different sample packs. I run them through two different 512-512 layer variational autoencoders, one with a 2d (position) bottleneck and another with 3d (color) bottleneck. I used librosa to extract the constant-q transform of each sound with 84 bins and 6 time steps making for a 504 element vector per sample. See also [kylemcdonald.net](http://kylemcdonald.net).   
[Deep Learning and Convolutional Neural Networks for Image Recognition](https://medium.com/@ageitgey/machine-learning-is-fun-part-3-deep-learning-and-convolutional-neural-networks-f40359318721#.xjacxtgrv) Adam Geitgey  
[Neural Network Architectures](http://linkis.com/github.io/kDnqR) Eugenio Culurciello  
[Navigating the Unsupervised Learning Landscape](http://linkis.com/github.io/kDnqR) Eugenio Culcurciello    
[OpenAI - Generative Models](https://openai.com/blog/generative-models/)    
[OpenAI Gym](https://gym.openai.com) A toolkit for developing and comparing reinforcement learning algorithms.  
[DeepMind Blog](https://deepmind.com/blog)  
[DeepLearning.net](http://deeplearning.net)   
[Deep Learning and Long-Term Investing](http://www.euclidean.com/deep-learning-long-term-investing-1)  
[Summaries and notes on Deep Learning research papers](https://github.com/dennybritz/deeplearning-papernotes) Danny Britz   

#### Types of Neural Networks
#### LSTM
[Time Series Prediction with LSTM Recurrent Neural Networks in Python with Keras](http://machinelearningmastery.com/time-series-prediction-lstm-recurrent-neural-networks-python-keras/) Jason Brownlee, July 21, 2016   
[Backpropagating an LSTM: A Numerical Example](https://blog.aidangomez.ca/2016/04/17/Backpropogating-an-LSTM-A-Numerical-Example/?utm_content=buffercbc38&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer) Aiden Gomez, April 17, 2016   
[RNN and LSTM Resources](http://handong1587.github.io/deep_learning/2015/10/09/rnn-and-lstm.html) Handy list of resources and tutorials.  
[NTM-Lasagne](https://github.com/snipsco/ntm-lasagne) A github library to create Neural Turing Machines (NTMs) in Theano using the Lasagne library  
[NTM-Lasagne: A Library for Neural Turing Machines in Lasagne](https://medium.com/snips-ai/ntm-lasagne-a-library-for-neural-turing-machines-in-lasagne-2cdce6837315#.gty844alz) Blog post by Tristan Deleu.   
[Awesome Recurrent Neural Networks](https://github.com/aidangomez/awesome-rnn) A curated list of resources dedicated to recurrent neural networks   
[How to teach logic to your neural networks](https://medium.com/autonomous-agents/how-to-teach-logic-to-your-neuralnetworks-116215c71a49#.gb7yyjxpf) Preetham     
[Attention and Augmented Recurrent Neural Networks](http://distill.pub/2016/augmented-rnns/) Chris Olah and Shan Carter, Google Brain, Sept. 8, 2016.       
[A Beginner’s Guide to Recurrent Networks and LSTMs](https://deeplearning4j.org/lstm) By deeplearning4j        

#### Visualization of Neural Networks  
[Visual Analysis for RNNs and LSTMs](http://lstm.seas.harvard.edu)   

#### TensorFlow
[TensorFlow Official Home](https://www.tensorflow.org)   
[TensorFlow:Large-Scale Machine Learning on Heterogeneous Distributed Systems]
(http://download.tensorflow.org/paper/whitepaper2015.pdf) Abadi et al. (2015) white paper by the Google TensorFlow team. **Read this first**  
[CS224D Lecture 7 - Introduction to TensorFlow](https://www.youtube.com/watch?v=L8Y2_Cq2X5s&feature=youtu.be) Video. Presented & published on 19th Apr 2016.    
[TensorFlow Scan Examples](https://nbviewer.jupyter.org/github/rdipietro/tensorflow-notebooks/blob/master/tensorflow_scan_examples/tensorflow_scan_examples.ipynb)  
[TensorFlow Playground](http://playground.tensorflow.org/#activation=tanh&regularization=L2&batchSize=10&dataset=circle&regDataset=reg-plane&learningRate=0.01&regularizationRate=0.1&noise=30&networkShape=8,2&seed=0.82868&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification) Fun and games with TensorFlow.  
[Tensor Flow Tutorials](https://github.com/aymericdamien/TensorFlow-Examples) Includes basic classifiers and NN.   
[TensorFlow with Rajat Monga](https://www.youtube.com/watch?v=wmw8Bbb_eIE) Video. Rajat Monga, TensorFlow Technical Lead & Manager, Google   
[First Contact with TensorFlow](http://www.jorditorres.org/first-contact-with-tensorflow/) Intro book by Jordi Torres.   
[TensorFlow Scan Examples](http://rdipietro.github.io/tensorflow-scan-examples/) Python notebook by Rob DiPietro.  
[The Good, Bad, & Ugly of TensorFlow](https://indico.io/blog/the-good-bad-ugly-of-tensorflow/) A survey of six months rapid evolution (+ tips/hacks and code to fix the ugly stuff)     
[Announcing SyntaxNet: The World's Most Accurate Parser (and Parsey McParseface)]
[The Ultimate List of TensorFlow Resources: Books, Tutorials, Libraries and More](https://hackerlists.com/tensorflow-resources/) From HackerLists.    
[Recurrent Highway Networks for Tensorflow and Torch](https://github.com/julian121266/RecurrentHighwayNetworks/)   
[TF Learn](https://github.com/tensorflow/tensorflow/tree/master/tensorflow/contrib/learn/python/learn) TF Learn is a simplified interface for TensorFlow, to get people started on predictive analytics and data mining. The library covers a variety of needs: from linear models to Deep Learning applications like text and image understanding.  
[Edward: A library for probabilistic modeling, inference, and criticism](https://arxiv.org/abs/1610.09787) Builds on top of TensorFlow.   

#### SyntaxNet & Parsey McParseface
SyntaxNet:an open-source neural network framework implemented in TensorFlow that provides a foundation for Natural Language Understanding (NLU) systems
Parsey McParseface: an English parser trained by Google that you can use to analyze English text
[SyntaxNet - Github](https://github.com/tensorflow/models/tree/master/syntaxnet)  
[Announcing SyntaxNet: The World’s Most Accurate Parser](http://googleresearch.blogspot.com/2016/05/announcing-syntaxnet-worlds-most.html) Google Research Blog, May 12, 2016, announcing SyntaxNet & Parsey McParseface. 
[Bossy girls, Parser McParseface, and why deep learning is not just another fad](https://petewarden.com/2016/05/15/bossy-girls-parser-mcparseface-and-why-deep-learning-is-not-just-another-fad/) Blog article by Pete Warden.       

#### Torch & Lua   
[Torch Cheatsheet](https://github.com/torch/torch7/wiki/Cheatsheet)  
[Getting Started with Torch](http://torch.ch/docs/getting-started.html#_)  
[Learn Lua](http://tylerneylon.com/a/learn-lua/)  
[Torch7 Google Group](https://groups.google.com/forum/#!forum/torch7) For discussing bugs, etc.  

Luarocks package management:

    $ luarocks list
    $ luarocks install image
      
Torch:  

    $ th
    th> torch.Tensor{1,2,3}
    th> dofile "file.lua"
    th> ?
    th> ? funcname
    th> os.exit()  
    $ th file.lua

Torch [Tensor class](https://github.com/torch/torch7/blob/master/doc/tensor.md)  
Torch [Tensor slicing and indexing](https://github.com/torch/torch7/blob/master/doc/tensor.md#querying-elements)  
Torch [Storage](https://github.com/torch/torch7/blob/master/doc/storage.md)  
Touch [Math Functions](https://github.com/torch/torch7/blob/master/doc/maths.md)    

#### Keras: Deep Learning library for Theano and TensorFlow
[Keras docs](http://keras.io) Official docs.   
[Deep Learning and Keras with François Chollet](http://softwareengineeringdaily.com/2016/01/29/deep-learning-and-keras-with-francois-chollet/) Article and podcast.   
[Deep Learning with Keras EuroScipy 2016](https://github.com/BKJackson/deep-learning-keras-euroscipy2016) From Lerio Maggio.     
[Introduction to Deep Learning with Keras](https://towardsdatascience.com/introduction-to-deep-learning-with-keras-17c09e4f0eb2) - How to use the Keras Deep Learning library, Jan 9, 2019  

#### Theano: Python library for fast multidimensional array math     
[Theano docs](http://deeplearning.net/software/theano/index.html)  
[GPU Computing with Theano](https://archive.org/details/Scipy2010-JamesBergstra-TransparentGpuComputingWithTheano) James Bergstra talk at SciPy 2010. Good 20 minute intro to Theano.    

#### ConvNetJS: Deep Learning in your browser
[ConvNetJS Home](http://cs.stanford.edu/people/karpathy/convnetjs/) Andrew Karpathy    

#### Spark
[The Unreasonable Effectiveness of Deep Learning on Spark](https://databricks.com/blog/2016/04/01/unreasonable-effectiveness-of-deep-learning-on-spark.html)  

#### Videos
[Deep Learning & Neural Turing Machines](https://www.youtube.com/watch?v=_H0i0IhEO2g) Alex Graves, June 20, 2016   

#### Tutorials & Notebooks
[A neural network in 11 lines of Python (Part 1)](https://iamtrask.github.io/2015/07/12/basic-python-network/)  
[A neural network in 13 lines of Python (Part 2 - Gradient Descent)](http://iamtrask.github.io/2015/07/27/python-network-part2/)  
[Deep learning – Convolutional neural networks and feature extraction with Python](http://blog.christianperone.com/2015/08/convolutional-neural-networks-and-feature-extraction-with-python/) Tutorial using  Lasagne, nolearn, theano, and scikit.learn.  
[Convolutional hypercolumns in Python](http://blog.christianperone.com/2016/01/convolutional-hypercolumns-in-python/)  Tutorial.     
[What My Deep Model Doesn't Know](http://mlg.eng.cam.ac.uk/yarin/blog_3d801aa532c1ce.html) Probabilistic modeling and uncertainty with deep learning. By Yarin Gal, Cambridge machine learning group.  
[NeuralForecast](https://github.com/maxpumperla/neuralforecast) The purpose of this library is using neural networks to replicate classical forecast models from the financial industry.   
[Calculus on Computational Graphs: Backpropagation](http://colah.github.io/posts/2015-08-Backprop/) August 31, 2015   
[An Intro to Deep Learning & Various Deep Learning Libraries](http://blog.algorithmia.com/introduction-to-deep-learning-2016/) By Algorithmia, Nov. 4, 2016    
[Advanced Deep Learning with Python](https://github.com/ivan-vasilev/advanced-deep-learning-with-python) - Github with notebooks 

#### Books
[Deep Learning](http://www.deeplearningbook.org) Ian Goodfellow, Yoshua Bengio and Aaron Courville (2016)    
[Advanced Deep Learning with Python](https://www.amazon.com/dp/B082DHGVT5/)

#### Courses  
[Dive Into Deep Learning](https://d2l.ai)  
[Spring 2019 Full Stack Deep Learning Bootcamp](https://fullstackdeeplearning.com/march2019) - Hands-on program for developers familiar with the basics of deep learning     
[Introduction to Deep Learning](https://niessner.github.io/I2DL/) - Prof. Matthias Nießner, TUM, 2019/2020  
[Stanford CS224d: Deep Learning for Natural Language Processing](http://cs224d.stanford.edu/syllabus.html)  
[Stanford CS231n: Convolutional Neural Networks for Visual Recognition](http://cs231n.stanford.edu/syllabus.html)  
[Oxford: Machine Learning & Neural Networks](https://www.cs.ox.ac.uk/people/nando.defreitas/machinelearning/) Course with  [Github practicals](https://github.com/oxford-cs-ml-2015) 
[CSC321 Winter 2015: Introduction to Neural Networks](http://www.cs.toronto.edu/~rgrosse/csc321/calendar.html) Roger Grosse & Nitish Srivastava, University of Toronto. Based largely on lectures produced by Geoff Hinton.     
[Neural Networks](https://www.youtube.com/watch?v=SGZ6BttHMPw&list=PL6Xpj9I5qXYEcOhn7TqghAJ6NAPrNmUBH) Hugo Larochelle  
[2016 Deep Learning Summer School](https://sites.google.com/site/deeplearningsummerschool2016/home) With lecture slides.   

#### Research Groups & People 
[Montreal Institute for Learning Algorithms](http://www.mila.umontreal.ca) Yoshua Bengio's group at U. Montreal.  
[Alex Graves Pubs at U Toronto](http://www.cs.toronto.edu/~graves/) RNN, LSTM Through 2013 or 2014   