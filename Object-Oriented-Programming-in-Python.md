
## Inheritance  
```
class Line(object):
    def __init__(self, c0, c1):
        self.c0 = c0
        self.c1 = c1

    def __call__(self, x):
        return self.c0 + self.c1*x

    def table(self, L, R, n):
        """Return a table with n points for L <= x <= R."""
        s = ''
        import numpy as np
        for x in np.linspace(L, R, n):
            y = self(x)
            s += '%12g %12g\n' % (x, y)
        return s

class Parabola(Line):
    """
    Adding only the code that we need for a parabola that is not 
    already written for class Line.
    """
    def __init__(self, c0, c1, c2):
        Line.__init__(self, c0, c1)  # let Line store c0 and c1
        self.c2 = c2

    def __call__(self, x):
        return Line.__call__(self, x) + self.c2*x**2
```
[Source](http://hplgit.github.io/primer.html/doc/pub/oo/._oo-readable001.html#sec:oo:inheritance)  

#### Calling a method in the superclass 
```
Line.methodname(self, arg1, arg2, ...)
# or
super(Parabola, self).methodname(arg1, arg2, ...)
```
[Source](http://hplgit.github.io/primer.html/doc/pub/oo/._oo-readable001.html#sec:oo:inheritance)  

#### OOP in Python  
[Introduction to Classes in Python](http://hplgit.github.io/primer.html/doc/pub/class/._class-solarized000.html) - By Hans Petter Langtangen, Jun. 14, 2016. Has a focus on scientific programming with Python.  
[Object-Oriented Programming in Python](http://hplgit.github.io/primer.html/doc/pub/oo/oo-bootstrap.html) - By Hans Petter Langtangen, Jun. 14, 2016.  
[Python Practice Book](http://anandology.com/python-practice-book/index.html) Lean, simple book. Includes OOP and functional programming.  
[Improve Your Python: Python Classes and Object Oriented Programming](https://jeffknupp.com/blog/2014/06/18/improve-your-python-python-classes-and-object-oriented-programming/) Good summary in one webpage.  By Jeff Knupp.   
[Intro to OOP in Python 3](https://en.wikibooks.org/wiki/Non-Programmer%27s_Tutorial_for_Python_3/Intro_to_Object_Oriented_Programming_in_Python_3)  
[Zetcode OOP Python Tutorial](http://zetcode.com/lang/python/oop/)  
[OOP Python - Tutorials Point](http://www.tutorialspoint.com/python/python_classes_objects.htm)  
[Python 3 Course: OOP](http://www.python-course.eu/python3_object_oriented_programming.php) - python-course.eu, one of the best imho