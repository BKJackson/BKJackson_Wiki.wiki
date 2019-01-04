
### Articles   
* [Profiling and Timing Code](https://jakevdp.github.io/PythonDataScienceHandbook/01.07-timing-and-profiling.html)  
* [Boost Your Jupyter Notebook Productivity](https://towardsdatascience.com/jupyter-notebook-hints-1f26b08429ad)  
* [Favorite iPython Notebook Tricks](https://www.quora.com/What-are-your-favorite-tricks-for-IPython-Notebook)    

#### Force jupyter to reload modules   

    %load_ext autoreload  
    %autoreload 2      

#### Two steps for using notebooks effectively  
Since notebooks are challenging objects for source control (e.g., diffs of the json are often not human-readable and merging is near impossible), we recommended not collaborating directly with others on Jupyter notebooks. There are two steps we recommend for using notebooks effectively:  

1. Follow a naming convention that shows the owner and the order the analysis was done in. We use the format <step>-<ghuser>-<description>.ipynb (e.g., 0.3-bull-visualize-distributions.ipynb).  

2. Refactor the good parts. Don't write code to do the same task in multiple notebooks. If it's a data preprocessing task, put it in the pipeline at src/data/make_dataset.py and load data from data/interim. If it's useful utility code, refactor it to src.  

[Source: Cookiecutter Data Science](http://drivendata.github.io/cookiecutter-data-science/)   

 