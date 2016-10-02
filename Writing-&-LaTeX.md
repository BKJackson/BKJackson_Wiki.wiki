#### On Writing
[MIT Resources for Mathematics Research Writing](http://ocw.mit.edu/courses/mathematics/18-821-project-laboratory-in-mathematics-spring-2013/writing/) Includes LaTeX resources.    
[The Science of Scientific Writing](http://www.americanscientist.org/issues/feature/the-science-of-scientific-writing/99999) G. Gopen and J. Swan (1990), American Scientist.  
[PhD: How to write a great research paper](http://research.microsoft.com/apps/video/default.aspx?id=168649&r=1) Simon Peyton-Jones, Microsoft Research. (video)  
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

#### CTAN - Comprehensive TEX Archive Network 
[CTAN Home](https://www.ctan.org) Homepage   
[CTAN root directory](http://ctan.sharelatex.com/tex-archive/)   

#### TeX/LaTeX Examples and Templates
[The TeX showcase](http://www.tug.org/texshowcase/) on tug.org  
[Free LaTeX Templates](http://www.latextemplates.com)  
[Overleaf LaTeX templates](https://www.overleaf.com/latex/templates/)  
[LaTeX Formatting for Thesis/Dissertation Preparation](http://www.eas.slu.edu/People/RBHerrmann/THESIS/thesis.html)  

#### Keeping Research Notes in LaTeX
[LaTeX templates for Notetaking](http://tex.stackexchange.com/questions/95677/a-good-template-for-note-taking) A stackexchange conversation.  
[WriteLaTeX (Now Overleaf) for Research](https://www.overleaf.com/blog/14-writelatex-for-research#.V_BJcjsqnfI) Blog post by Mikhail Klassen on how he used WriteLaTeX for Research to maintain a research diary.   

#### LaTeX and arXiv
[Notes on posting to the arXiv](https://math.berkeley.edu/~gbergman/papers/arXiv.html) UC Berkeley math notes  
[Submission instructions for posting to arXiv](http://front.math.ucdavis.edu/submissions) US Davis math notes  
[Tips for Submitting to arXiv for the first time](https://mandymejia.wordpress.com/2014/09/18/tips-for-using-arxiv-for-the-first-time/) Mandy Mejia    

### MacTeX 2015   
[MacTeX](http://www.tug.org/mactex/) Download page.   
[Fixing links and paths in MacTEX-2015 for Mac OS X El Capitan](https://tug.org/mactex/UpdatingForElCapitan.pdf) Herbert Schulz.   

### TeXShop
To remove Aux files that might be causing typesetting problems, click File -> Trash Aux Files (Ctl-Cmd-A)  

### BibDesk
[Importing BibTeX records in BibDesk from Title, DOI, or just the PDF](https://www.youtube.com/watch?v=cTBJW85RuJs) YouTube intro by Ken Mankoff.  
[mankoff/BibDeskAppleScripts](https://github.com/mankoff/BibDeskAppleScripts)   
[BibDesk AppleScripts by Andreas Fischlin](http://se-server.ethz.ch/staff/af/bibdesk/index.html)  
TeXShop & BibDesk:  
- Enable BibDesk plugin by checking TeXShop -> Preferences -> Source -> Editor -> BibDesk Completions.  
- The required bib file must be open to be used with the current tex document.    

#### List of Utilities Included with MacTeX (2015)
TeX - main TeX program  
XeTeX - extended TeX version with Unicode and native font support  
LaTeX - macro package  
AMSTeX - macro package  
ConTeXt - macro package, includes and works with LuaTeX and XeTeX  
TeXShop - GUI front end for TeX *Start Here*  Note: Had to change engine path to /Library/TeX/texbin to make typeset work.   
Ghoscript-9.16 - postscript interpreter used by some TeX utilities. But can use the /usr/bin/pstopdf distiller that comes with Mac OS X.    
BibDesk - editor for BibTeX databases  
LaTeXiT - a utility to typeset LaTeX equations and export the resulting PDF by drag and drop  
[TeX Live Utility](http://amaxwell.github.io/tlutility/) - Package manager for updating TeX Live 2015 packages. Can configure paper size in TeX.  Calls tlmgr, the command line utility.  
Excalibur - a spell checker for TeX source code  
BasicTeX-2015
Useful commands to know:  

    tlmgr update --list
    tlmgr update --all
    tlmgr update --self


    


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