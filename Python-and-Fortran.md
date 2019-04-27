
## Notes from Scipy F2PY Users Guide  
[F2PY Users Guide and Reference Manual](https://docs.scipy.org/doc/numpy/f2py/)   
[Three ways to wrap Fortran or C functions to Python](https://docs.scipy.org/doc/numpy/f2py/getting-started.html)   

### To see numpy.f2py help doc and flag definitions run this (without arguments)    
```
$ python -m numpy.f2py
```


### The quick way 
The quickest way to wrap the Fortran subroutine FIB to Python is to run   
```
$ python -m numpy.f2py -c fib1.f -m fib1  
```  
Flags:  
-c <fortranfilename>: Compiles fortran files and build extension files  
-m <modulename> : Name of the output module  
