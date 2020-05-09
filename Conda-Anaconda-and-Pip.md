#### Docs & Frequently Used Commands
[Official Conda docs](http://conda.pydata.org/docs/index.html)  
[Conda Cheatsheet (PDF)](http://conda.pydata.org/docs/_downloads/conda-cheatsheet.pdf)  
[Anaconda Navigator](https://docs.continuum.io/anaconda/navigator) Replaces old Launcher app.  
[Managing Python with Conda](http://conda.pydata.org/docs/py2or3.html)  

    $ conda search --outdated
    $ conda update --all  
    $ conda remove --name enva pkg    # remove pkg from environment enva
    $ conda remove pkg                # remove pkg from active environment    


[Anaconda package list](http://docs.continuum.io/anaconda/pkg-docs)  

    $ conda list  

[A Handy Chart Comparing conda vs. pip vs. virtualenv](http://conda.pydata.org/docs/_downloads/conda-pip-virtualenv-translator.html)  
[Create virtual environments for python with conda](http://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/)  

    $ conda create -n py27env python=2.7 
    $ source activate py27env  # OSX
    $ activate py27env # Windows
    $ conda info -e
    $ source deactivate  
    $ conda env remove -n py27env

#### Pip
[pip docs](https://pip.pypa.io)  
[What is the difference between pip and conda?](http://stackoverflow.com/questions/20994716/what-is-the-difference-between-pip-and-conda) See also the note on installing python packages from source using conda build.  
[How to keep track of pip installed packages in an Anaconda (conda) env](http://stackoverflow.com/questions/18640305/how-to-keep-track-of-pip-installed-packages-in-an-anaconda-conda-env?rq=1) See pip installed with conda ~/anaconda/bin/pip.  

#### Record an environment's current package list into requirements.txt  

    pip freeze > requirements.txt  

#### Install packages from requirements.txt  

    pip install -r requirements.txt  

### Pipenv  
[Virtual Environments for Data Science: Running Python and Jupyter with Pipenv](https://towardsdatascience.com/virtual-environments-for-data-science-running-python-and-jupyter-with-pipenv-c6cb6c44a405#f91f-d040f09f69cf) - Setting up a virtual environment for Python, Feb 12, 2020   


#### Doing stuff with conda
[A Sample Python Environment Workflow with Conda](http://stiglerdiet.com/blog/2015/Nov/24/my-python-environment-workflow-with-conda/) A blog article by Tim Hopper.  
[Building conda packages doc](http://conda.pydata.org/docs/building/meta-yaml.html)  

#### Groups
[Continuum.io Conda Google Group](https://groups.google.com/a/continuum.io/forum/#!forum/conda)  
[Continuum.io Anaconda Google Group](https://groups.google.com/a/continuum.io/forum/#!forum/anaconda)  