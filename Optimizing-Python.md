* [Why Python is Slow: Looking Under the Hood](https://jakevdp.github.io/blog/2014/05/09/why-python-is-slow/) - Jake VDP, May 2014  


#### Vectorization  
* What it is: Reducing the number of explicit for-loops in your code  
[Losing you Loops: Fast Numerical Computing with NumPy](https://www.youtube.com/watch?v=EEUXKG97YRw)    


#### Using %timeit 
Example:  
```
    def func_python(N):  
        d = 0.0  
        for i in range(N):  
            d += (i % 3 - 1) * i  
        return d  
```

Usage:  

    %timeit func_python(10000)



#### Cython  
[Optimization of Scientific Code with Cython: Ising Model](http://jakevdp.github.io/blog/2017/12/11/live-coding-cython-ising-model/)  
  