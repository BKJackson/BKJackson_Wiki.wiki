#### On Writing
[The Science of Scientific Writing](http://www.americanscientist.org/issues/feature/the-science-of-scientific-writing/99999) G. Gopen and J. Swan (1990), American Scientist.  

#### LaTeX
[MIT 2015 Intro to LaTeX](http://web.mit.edu/rsi/www/pdfs/new-latex.pdf)  Good, up-to-date summary document.  

*Hello LaTeX Example*  
Write a .tex file in a text editor, save in MiniPaper folder (or whatever name):  

    % this is hello.tex
    \documentclass{article}
    \begin{document}
       Hello, \LaTeX!
    \end{document}

Compile using Makefile  

    $ cd ~/MiniPaper/
    $ make hello.pdf

Preview the results  

    $ evince hello.pdf &

Select templates using \documentclass  
- book  
- report  
- article  
- letter  
- beamer    
- and more...   

#### BibTeX
