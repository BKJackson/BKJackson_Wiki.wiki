## Official setup info
[TensorFlow Download & Setup Page (r0.11)](https://www.tensorflow.org/versions/r0.11/get_started/index.html#introduction)  
[Setup GPU for Mac OSX](https://www.tensorflow.org/versions/r0.11/get_started/os_setup.html#optional-setup-gpu-for-mac)   

## Setup info by individuals
[How to enable cuda support for tensor flow on Mac OS X (Updated on April:2016 Tensorflow 0.8)](https://gist.github.com/Mistobaan/dd32287eeb6859c6668d) Github Gist by Mistobaan/tensorflow_cuda_osx.md. "These instructions will explain how to install tensorflow on mac with cuda enabled GPU support."     
[How to fix dyld: Library not loaded: @rpath/libcudart.7.5.dylib issue when you build tensorflow on your Mac](https://github.com/JimmyKon/tensorflow_build_issue_fix/tree/master) JimmyKon/tensorflow_build_issue_fix     

## Tensorflow issues from github repository  
### Open  
[All Open Issues for TensorFlow on Github](https://github.com/tensorflow/tensorflow/issues)   

### Closed    
[Tensorflow with GPU on Mac OSX: Works in Python but NOT IPython #3321](https://github.com/tensorflow/tensorflow/issues/3321) Closed on 7/28/2016   


## Python Homebrew/brew notes & articles  
[OS X - Deciding between anaconda and homebrew Python environments](http://stackoverflow.com/questions/33541876/os-x-deciding-between-anaconda-and-homebrew-python-environments) Stackoverflow   
[wget Sanity after Installing Homebrew and F*cking Up PATH/PYTHONPATH](http://mathamy.com/homebrew-path-pythonpath.html)        
[Homebrew Terminology Doc](https://github.com/Homebrew/brew/blob/master/docs/Formula-Cookbook.md#homebrew-terminology)   
   
**Homebrew/brew Notes:**    
Homebrew uses Git for downloading updates and contributing to the project.  
Homebrew installs Kegs to the `Cellar` and then symlinks some of the installation into `/usr/local`.  
Check `/usr/lib` for dependencies.  
`Cask` is an extension of homebrew to install macOS native apps.   
Packages (formulae) are installed in `/usr/local/Homebrew/Library/Taps/homebrew/homebrew-core/Formula`.   
A Bottle is a pre-built Keg that is used instead of building from source (they have extension .bottle.tar.gz).  

    $ brew update
    $ brew ls         # see kegs in your Cellar
    $ brew install --debug --verbose $FORMULA     # debug installation
    $ brew install $FORMULA      




  