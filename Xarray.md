

#### Selecting data by time  
```
x.sel(time='2000-01-01')  
or
x.mean(dim='time')  
```  

#### Doing math easily with xarray  
```
x - x.mean(dim='time)  
```  


## When to use Pandas instead of xarray   
From [xarray docs](http://xarray.pydata.org/en/stable/faq.html):  
That said, you should only bother with xarray if some aspect of data is fundamentally multi-dimensional. If your data is unstructured or one-dimensional, pandas is usually the right choice: it has better performance for common operations such as groupby and you’ll find far more usage examples online.  

