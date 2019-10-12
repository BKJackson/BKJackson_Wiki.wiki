#### Split-apply-combine operations with Dask  
```
ds_by_season = ds.groupby('time.season').mean('time')
t2m_range = abs(ds_by_season.sel(season='JJA') - ds_by_season.sel(season='DJF')).t2m  
result = t2m_range.load()  
```  


## Dask and Geographic Maps   
[Out-of-Core Dataframes in Python: Dask and OpenStreetMap](https://jakevdp.github.io/blog/2015/08/14/out-of-core-dataframes-in-python/) - Jake VDP  

  
## Manifold AI Series on Dask  
[Using Dask in Machine Learning: Best Practices](https://www.manifold.ai/blog/dask-for-machine-learning) - Jason Carpenter, 1/31/2019, ManifoldAI       


## Dask articles  
[How to handle large datasets in Python with Pandas and Dask](https://towardsdatascience.com/how-to-handle-large-datasets-in-python-with-pandas-and-dask-34f43a897d55)   

## Dask examples with code  
[Math with Numpy & Dask](https://github.com/nicolasholland/VariousProjects/blob/master/notebooks/Math%20with%20Numpy%20%26%20Dask.ipynb) - In this notebook we use numpy and dask to implement a linear function, numerical integration and an ordinary differential equation and we look at the corresponding dask graphs.    
