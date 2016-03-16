### Programming in Python
[Porting Python 2 code to Python 3](http://www.diveintopython3.net/porting-code-to-python-3-with-2to3.html) Includes handy, easy-to-skim tables with equivalent Python 2 and 3 commands.

[Python Practice Book](http://anandology.com/python-practice-book/index.html) Lean, simple book. Includes OOP and functional programming.

### Anaconda & Conda
[Official Conda docs](http://conda.pydata.org/docs/index.html)

[Managing Python with Conda](http://conda.pydata.org/docs/py2or3.html)  

    $ conda search --outdated
    $ conda update --all  

[Anaconda package list](http://docs.continuum.io/anaconda/pkg-docs)  

    $ conda list  

[A Handy Chart Comparing conda vs. pip vs. virtualenv](http://conda.pydata.org/docs/_downloads/conda-pip-virtualenv-translator.html)  

[Create virtual environments for python with conda](http://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/)  

    $ conda create -n py27env python=2.7 anaconda 
    $ source activate py27env  # OSX
    $ activate py27env # Windows
    $ conda info -e
    $ source deactivate  
    $ conda env remove -n py27env

[What is the difference between pip and conda?](http://stackoverflow.com/questions/20994716/what-is-the-difference-between-pip-and-conda) See also the note on installing python packages from source using conda build. 

[How to keep track of pip installed packages in an Anaconda (conda) env](http://stackoverflow.com/questions/18640305/how-to-keep-track-of-pip-installed-packages-in-an-anaconda-conda-env?rq=1) See pip installed with conda ~/anaconda/bin/pip.

[A Sample Python Environment Workflow with Conda](http://stiglerdiet.com/blog/2015/Nov/24/my-python-environment-workflow-with-conda/)  

[Building conda packages doc](http://conda.pydata.org/docs/building/meta-yaml.html)

[Continuum.io Conda Google Group](https://groups.google.com/a/continuum.io/forum/#!forum/conda)

[Continuum.io Anaconda Google Group](https://groups.google.com/a/continuum.io/forum/#!forum/anaconda)

### Python on Windows

[Reading and Writing Files](https://automatetheboringstuff.com/chapter8/)