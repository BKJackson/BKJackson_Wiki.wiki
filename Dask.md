
#### Split-apply-combine operations with Dask  
```
ds_by_season = ds.groupby('time.season').mean('time')
t2m_range = abs(ds_by_season.sel(season='JJA') - ds_by_sesason.sel(season='DJF')).t2m  
result = t2m_range.load()  
```  


#### Manifold AI Series on Dask  
[Using Dask in Machine Learning: Best Practices](https://www.manifold.ai/blog/dask-for-machine-learning) - Jason Carpenter, 1/31/2019, ManifoldAI       


## xarray and Dask 
(xarray used to be called xray)  
[xray + dask: out-of-core, labeled arrays in Python](http://stephanhoyer.com/2015/06/11/xray-dask-out-of-core-labeled-arrays/) - Dask is a new Python library that extends NumPy to out-of-core datasets by blocking arrays into small chunks and executing on those chunks in parallel. It allows xray to easily process large data and also simultaneously make use of all of our CPU resources.    
[Parallel computing with xarray and Dask](http://xarray.pydata.org/en/stable/dask.html)   
