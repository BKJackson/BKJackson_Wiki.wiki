

## Articles / Tutorials   
[A short guide on using f2py to call Fortran subroutines from Python](https://notmatthancock.github.io/2017/02/10/calling-fortran-from-python.html)   
[Fortran to Python Interface Generator with an Application to Aerospace Engineering](https://pdfs.semanticscholar.org/4f81/467379ac84176a50d7f4e85b0e7e24869067.pdf) - uses f2py    
[Integrating Fortran with PyNE](https://pyne.io/devsguide/fortran.html) - a Spatial Solver, uses the CMAKE build system to create the f2py interface (specifies CMAKELISTS.TXT files). PyNE is The Nuclear Engineering Toolkit, a suite of tools to aid in computational nuclear science & engineering.     
[Compiling multiple modules with f2py](https://notmatthancock.github.io/2017/03/07/multiple-modules-with-f2py.html)  
[Calling Fortran routines from Python](https://www.numfys.net/howto/F2PY/) - This tutorial gives a quick introduction to the F2PY package.    
[Using fortran from python](http://arogozhnikov.github.io/2015/11/29/using-fortran-from-python.html) - The most convenient way to experiment with python + fortran is fortran-magic for ipython.  

## Downloading Fortran   
[Binaries available for gfortran - GCC Wiki](https://gcc.gnu.org/wiki/GFortranBinaries)  
[Homebrew Custom GCC and Cross Compilers Docs](https://docs.brew.sh/Custom-GCC-and-cross-compilers#custom-gcc-and-cross-compilers) - Use this to download to Mac OSX       

## Notes from Scipy F2PY Users Guide  
[F2PY Users Guide and Reference Manual](https://docs.scipy.org/doc/numpy/f2py/)   
[Three ways to wrap Fortran or C functions to Python](https://docs.scipy.org/doc/numpy/f2py/getting-started.html)   
[Using F2PY](https://docs.scipy.org/doc/numpy/f2py/usage.html)   
[Using F2PY bindings in Python](https://docs.scipy.org/doc/numpy/f2py/python-usage.html)   
[Using Python as glue](https://docs.scipy.org/doc/numpy-1.10.0/user/c-info.python-as-glue.html) - SciPy explanation   

#### To see numpy.f2py help doc and flag definitions run this (without arguments)    
```
$ python -m numpy.f2py
```


#### The quick way 
The quickest way to wrap the Fortran subroutine FIB to Python is to run   
```
$ python -m numpy.f2py -c fib1.f -m fib1  
```  
Flags:  
-c <fortranfilename>: Compiles fortran files and build extension files (fib1.cpython-36m-darwin.so)   
-m <modulename> : Name of the output module (fib1.pyf)   


#### The smart way  
When to use this method: Suitable for wrapping (e.g. third party) Fortran codes for which modifications to their source codes are not desirable nor even possible.  

First, create a signature file from fib1.f by running   
```
$ python -m numpy.f2py fib1.f -m fib2 -h fib1.pyf  
```  
Flags:  
-h <filename> : Writes signatures of the fortran routines to file <filename> (.pyf files) and exits. You can then edit <filename> and use it instead of <fortran files>.  If <filename>==stdout then the signatures are printed to stdout.  

Second, edit the fib1.pyf file, saved as fib2.pyf. (See [docs](https://docs.scipy.org/doc/numpy/f2py/getting-started.html).)  

Then compile    
python -m numpy.f2py -c fib2.pyf fib1.f  

#### The quick and smart way  
When to use this method:   If editing Fortran codes is acceptable, then the generation of an intermediate signature file can be skipped in most cases. Namely, F2PY specific attributes can be inserted directly to Fortran source codes using the so-called F2PY directive. A F2PY directive defines special comment lines (starting with Cf2py, for example) which are ignored by Fortran compilers but F2PY interprets them as normal lines. (See [docs](https://docs.scipy.org/doc/numpy/f2py/getting-started.html).)     

```
python -m numpy.f2py -c -m fib3 fib3.f
```
#### Flags for choosing fortran compilers (only effective with -c flag)     
--help-fcompiler : List available Fortran compilers and exit  
--f77exec= : Specify the path to the F77 compiler   
--f90exec= : Specify the path to the F90 compiler


#### Notes from [Fortran to Python Interface Generator with an Application to Aerospace Engineering](https://pdfs.semanticscholar.org/4f81/467379ac84176a50d7f4e85b0e7e24869067.pdf) - uses f2py   
Wrappers created with f2py enable the following operations:   
• Call Fortran routines from Python  
 – Fortran 77/90/95 routines  
 – Fortran 90/95 module routines  
• Access Fortran data from Python    
 – Fortran 77 common block variables   
 – Fortran 90/95 module variables   
• Call Python functions from Fortran    

[LFortran](https://lfortran.org) - LFortran is a modern open-source (BSD licensed) interactive Fortran compiler built on top of LLVM. It can execute user’s code interactively to allow exploratory work (much like Python, MATLAB or Julia) as well as compile to binaries with the goal to run user’s code on modern architectures such as multi-core CPUs and GPUs.  

