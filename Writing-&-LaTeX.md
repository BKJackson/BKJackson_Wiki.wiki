#### On Writing
[MIT Resources for Mathematics Research Writing](http://ocw.mit.edu/courses/mathematics/18-821-project-laboratory-in-mathematics-spring-2013/writing/) Includes LaTeX resources.    
[The Science of Scientific Writing](http://www.americanscientist.org/issues/feature/the-science-of-scientific-writing/99999) G. Gopen and J. Swan (1990), American Scientist.  
[Writing a Research Paper in Mathematics](http://web.mit.edu/jrickert/www/mathadvice.html) A. Reiter (1995).  
[Tips on Research Paper Writing, Style, Tone](http://web.mit.edu/jrickert/www/paperadvice.html)  
[Science Writing Pet Peeves](http://blogs.uoregon.edu/4dbio/2013/06/18/science-writing-pet-peeves/) One biologist's list of pet peeves.  

#### LaTeX
[LaTeX Project Home](https://latex-project.org)  
[Obtaining LaTeX](http://www.latex-project.org/ftp.html) From official LaTeX project home.  
[MacTeX](http://www.tug.org/mactex/) Download page.    
[MIT 2015 Intro to LaTeX](http://web.mit.edu/rsi/www/pdfs/new-latex.pdf)  Good, up-to-date summary document.  
[American Mathematical Society LaTeX Resource Page](http://www.ams.org/publications/authors/tex/amslatex)     
[LaTeX for academics and researchers who (think they) don’t need it](https://www.tug.org/TUGboat/tb28-1/tb88flom.pdf) Peter Flom.   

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