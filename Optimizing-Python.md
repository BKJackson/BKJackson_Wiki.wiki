* [Why Python is Slow: Looking Under the Hood](https://jakevdp.github.io/blog/2014/05/09/why-python-is-slow/) - Jake VDP, May 2014  
* [How to profile memory usage in Python](https://www.pluralsight.com/blog/tutorials/how-to-profile-memory-usage-in-python)  
* [7 tips to Time Python scripts and control Memory & CPU usage](http://www.marinamele.com/7-tips-to-time-python-scripts-and-control-memory-and-cpu-usage)  
* [memory_profiler Docs](https://pypi.org/project/memory-profiler/)  

### Optimizing .py Files  
* [Profiling and reducing memory consumption in Python](https://vknight.org/unpeudemath/python/2016/09/26/Profiling-and-reducing-memory-consumption-in-python.html)  
* [Faster Python Programs - Measure, don't Guess](https://www.python-academy.com/download/europython2017/profiling.pdf)  

### Jupyter Notebooks  
* [Profiling and Timing Code](https://jakevdp.github.io/PythonDataScienceHandbook/01.07-timing-and-profiling.html)  
* [Boost Your Jupyter Notebook Productivity](https://towardsdatascience.com/jupyter-notebook-hints-1f26b08429ad)  
* [Favorite iPython Notebook Tricks](https://www.quora.com/What-are-your-favorite-tricks-for-IPython-Notebook)    

#### Vectorization  
* What it is: Reducing the number of explicit for-loops in your code  
[Losing your Loops: Fast Numerical Computing with NumPy](https://www.youtube.com/watch?v=EEUXKG97YRw)    


#### Using %timeit  
```
    def func_python(N):  
        d = 0.0  
        for i in range(N):  
            d += (i % 3 - 1) * i  
        return d  
```

Usage:  

    %timeit func_python(10000)

#### Using line_profiler   
```
    import line_profiler
    lp = line_profiler.LineProfiler()
    lp.add_function(some_useless_slow_function)
    lp.runctx('some_useless_slow_function()', locals=locals(), globals=globals())
    lp.print_stats()

```


#### Cython  
[Optimization of Scientific Code with Cython: Ising Model](http://jakevdp.github.io/blog/2017/12/11/live-coding-cython-ising-model/) - Jake VDP, Dec. 2017  
[Cython Tutorials](https://cython.readthedocs.io/en/latest/src/tutorial/) - Official Cython documentation   
[Numba vs. Cython](http://jakevdp.github.io/blog/2012/08/24/numba-vs-cython/) - Jake VDP, Aug. 2012   
[Numba vs. Cython: Take 2](http://jakevdp.github.io/blog/2013/06/15/numba-vs-cython-take-2/) - Jake VDP, June 2013     


#### JIT - Just-in-time compilation  
[LLVM Compiler Infrastructure](http://llvm.org)    