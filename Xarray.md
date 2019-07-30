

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

