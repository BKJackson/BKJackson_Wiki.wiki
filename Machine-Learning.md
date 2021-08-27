#### Machine Learning Subpages:  
* [Probabilistic Modeling](https://github.com/BKJackson/BKJackson_Wiki/wiki/Bayesian-Modeling)  
* [Time Series Modeling](https://github.com/BKJackson/BKJackson_Wiki/wiki/Time-Series-Modeling)   
* [Computer Vision](https://github.com/BKJackson/BKJackson_Wiki/wiki/Computer-Vision)
* [Databases](https://github.com/BKJackson/BKJackson_Wiki/wiki/Databases)  
* [Graphs & Complex Networks](https://github.com/BKJackson/BKJackson_Wiki/wiki/Graphs-and-Complex-Networks)   
* [Information Theory](https://github.com/BKJackson/BKJackson_Wiki/wiki/Information-Theory)  
* [Machine Learning Pipelines & Stacks](https://github.com/BKJackson/BKJackson_Wiki/wiki/Machine-Learning-Pipelines-And-Stacks)  
* [Mapping & Machine Learning]()
* [Natural Language Processing](https://github.com/BKJackson/BKJackson_Wiki/wiki/Natural-Language-Processing)  
* [Neural Networks & Deep Learning](https://github.com/BKJackson/BKJackson_Wiki/wiki/Neural-Networks-&-Deep-Learning)  
* [Parallel Programming & GPUs](https://github.com/BKJackson/BKJackson_Wiki/wiki/Parallel-Programming) 
* [Quantum Computing](https://github.com/BKJackson/BKJackson_Wiki/wiki/Quantum-Computing)    
* [Reinforcement Learning](https://github.com/BKJackson/BKJackson_Wiki/wiki/Reinforcement-Learning)  
* [Classification Methods](https://github.com/BKJackson/BKJackson_Wiki/wiki/Classification-Methods)  
* [Evolutionary Algorithms](https://github.com/BKJackson/BKJackson_Wiki/wiki/Evolutionary-Algorithms)  
* [Physics Informed Machine Learning](https://github.com/BKJackson/BKJackson_Wiki/wiki/Physics-Informed-Machine-Learning)  


## AutoML and Pipelines    
[Introduction to Automated Machine Learning](http://donsoft.io/intro-to-ml/automated#/) - Slides by Donald Whyte (Dec. 2016), [Github](https://github.com/DonaldWhyte/intro-to-ml)  
[Simple Machine Learning Pipeline](https://towardsdatascience.com/simple-machine-learning-pipeline-770eb3f08a2d) - Bringing together all essential parts to build a simple, but powerful Machine Learning pipeline. This will cover Keras/TensorFlow model training, testing, auto re-training, and REST API   

#### Misc Machine Learning Links
[Classifier calibration](http://fastml.com/classifier-calibration-with-platts-scaling-and-isotonic-regression/)  Useful when a classifier outputs probabilities.  
[10 more lessons learned from building real-life Machine Learning Systems](http://www.slideshare.net/SessionsEvents/xavier-amatriain-vp-of-engineering-quora-at-mlconf-sf-111315), Xavier Amatriain, VP of Engineering, Quora at MLconf SF, 11/13/15  
[The future of machine learning at Pinterest](https://engineering.pinterest.com/blog/future-machine-learning-pinterest) Jan 2015   
[Open AI Gym](https://gym.openai.com) Reinforcement learning.   
[Under the hood: PinQueue, a generic content review system](https://engineering.pinterest.com/blog/under-hood-pinqueue-generic-content-review-system) "To date, PinQueue has helped us process more than three million items in more than 600 queues." March 11, 2106      
[Automatically Categorizing Yelp Businesses](http://engineeringblog.yelp.com/2015/09/automatically-categorizing-yelp-businesses.html) A multi-label classification problem.   
[How we increased active Pinners - By Optimizing Copy](https://engineering.pinterest.com/blog/how-we-increased-active-pinners-one-simple-trick) On the Copytune framework for optimizing copy.    
[Log Sum of Exponentials for Robust Sums](http://andrewgelman.com/2016/06/11/log-sum-of-exponentials/) Andrew Gelman.  About overflow, underflow errors.    
[Memo Akten's ML Resources](https://medium.com/@memoakten/selection-of-resources-to-learn-artificial-intelligence-machine-learning-statistical-inference-23bc56ba655#.uajy75ygn)     
[R2D3 Visual Intro to Machine Learning](http://www.r2d3.us/visual-intro-to-machine-learning-part-1/) Nice use of d3 graphics for illustrating decision trees.   
[Organizing an ML Project Portfolio](https://www.dataquest.io/blog/data-science-portfolio-machine-learning/) Covers git setup, python, etc.  
[Time Series Prediction With Deep Learning in Keras](http://machinelearningmastery.com/time-series-prediction-with-deep-learning-in-python-with-keras/) Jason Brownlee      
[How Beginners Get It Wrong In Machine Learning](http://machinelearningmastery.com/beginners-get-it-wrong/) J. Brownlee   
[Business Machine Learning](https://github.com/firmai/business-machine-learning) - A curated list of practical business machine learning   
[Adaptive Basis Functions](http://www.oranlooney.com/post/adaptive-basis-functions/) - Tutorial with python code examples  

### Basic curve fitting
[Basic curve fitting with python](https://towardsdatascience.com/basic-curve-fitting-of-scientific-data-with-python-9592244a2509)  

#### Least squares fitting with scipy.optimize   

```
def model(theta, x):
    b, m = theta
    return m * x + b

def least_abs_deviation(theta, x, y):
    return np.sum(abs(model(theta, x) - y))

def least_squares(theta, x, y):
    return np.sum((model(theta, x) - y) ** 2)

from scipy.optimize import fmin
theta_guess = [0, 1]

theta_LAD = fmin(least_abs_deviation, theta_guess, args=(x, y))
theta_LS = fmin(least_squares, theta_guess, args=(x, y))
```


#### Scikit-Learn  
[5-Minute Rundown of Model Development with Scikit-learn](https://towardsdatascience.com/5-minute-rundown-of-scikit-learn-for-complete-beginners-c7dc06a5ca17) - Apr 19, 2020  
[Random Forests in Python](http://blog.yhat.com/posts/python-random-forest.html) Yhat   
[Python/Sklearn Framework for Approaching (Almost) Any Machine Learning Problem](http://blog.kaggle.com/2016/07/21/approaching-almost-any-machine-learning-problem-abhishek-thakur/) A. Thakur, 7/21/2016     
[Scikit-learn Probability Calibration](http://scikit-learn.org/stable/modules/calibration.html)  
[Scikit-learn Tutorials](http://scikit-learn.org/stable/tutorial/index.html)  


#### Gradient Descent
[An overview of gradient descent optimization algorithms](http://sebastianruder.com/optimizing-gradient-descent/) Nice overview by Sebastian Ruder.        

#### Basic Statistics  
[PennState Statistics 501 Online Course](https://newonlinecourses.science.psu.edu/stat501/node/2/)   

#### Engineering
[API First for Data Science](http://engineering.pivotal.io/post/api-first-for-data-science/) Pivotal Labs    
[Non-Mathematical Feature Engineering techniques for Data Science](https://codesachin.wordpress.com/2016/06/25/non-mathematical-feature-engineering-techniques-for-data-science/) The biggest gains usually come from being smart about representing data, rather than using some sort of complex algorithm.   

#### Books
[Artificial Intelligence: A Modern Approach](http://aima.cs.berkeley.edu) Stuart Russell and Peter Norvig (2009)  
  [Appendix A. Mathematical Background](http://aima.cs.berkeley.edu/newchapa.pdf) From Russell and Norvig (2009). A handy summary of math needed for machine learning.  
[Foundations of Data Science (Draft, May 2015)](http://www.cs.cornell.edu/jeh/bookMay2015.pdf), by Blum, Hopcroft, and Kannan. Check [here](http://www.cs.cornell.edu/jeh/) for more recent drafts.  
[Planning Algorithms](http://planning.cs.uiuc.edu) By Steven M. LaValle (2006)   
[Compilation: The AI Programmer's Bookshelf](http://alumni.media.mit.edu/~jorkin/aibooks.html)   
[Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/html/htmledition/irbook.html)  

#### Courses  
[Cornell CS4780/CS5780 Machine Learning for Intelligent Systems](http://www.cs.cornell.edu/courses/cs4780/2018fa/index.html) - Fall 2018  
[Berkeley CS188x_1 Artificial Intelligence](https://courses.edx.org/courses/BerkeleyX/CS188x_1/1T2013/info) Semester-long course with materials hosted on edX.   
[Andrew Ng's Coursera Machine Learning Course Video Lectures & Materials](https://class.coursera.org/ml-003/lecture)   
[All of Andrew Ng's Machine Learning Course in Python](http://www.johnwittenauer.net/machine-learning-exercises-in-python-part-1/) John Wittenauer   
[Notes for Andrew Ng's Stanford machine learning course](http://www.holehouse.org/mlclass/), Alex Holehouse  
[CS 598: Algorithms for Big Data](https://courses.engr.illinois.edu/cs598csc/fa2014/), taught by Chandra Chekuri at UIUC, Fall 2014  
[Machine Learning for Artists](http://ml4a.github.io/classes/itp-S16/) (github) ITP-NYU camp session taught by @genekogan.  

#### Research Groups & People
[Microsoft Research](http://research.microsoft.com/en-us/default.aspx)  
[DMLC for Scalable and Reliable Machine Learning](http://dmlc.ml)    
[Jason Weston](http://www.thespermwhale.com/jaseweston/)    

#### Journals
[JMLR - Machine Learning Open Source Software](http://www.jmlr.org/mloss/)  

#### ICML @ NYC June 19-24, 2016  
[ICML 2016 Conference Papers](http://jmlr.org/proceedings/papers/v48/)  
[ICML 2016 Workshops](http://icml.cc/2016/?page_id=1519)  
[ICML 2016 Tutorials](http://icml.cc/2016/?page_id=97)  

#### Videos
[Machine Learning Recipes](https://www.youtube.com/watch?v=cKxRvEZd3Mw) Google Developers   
[Causal Reasoning and Learning Systems](https://www.youtube.com/watch?v=6NDAt0qgFfU)  Leon Bottou, Sackler Big Data Colloquium, March 26-27, 2015  
[ICML 2016 Webcast](http://techtalks.tv/icml2016/) NYC.      

#### Blogs  
[FastML](http://fastml.com)  

#### Misc Data Stuff (Not necessarily ML)
[How to Create Interactive Tile Maps in Excel](http://policyviz.com/interactive-tile-grid-maps/)  
[Diffbot](https://www.diffbot.com) AI webcrawler     
[Diffbot Custom API](https://www.diffbot.com/products/custom/) Includes tutorials   