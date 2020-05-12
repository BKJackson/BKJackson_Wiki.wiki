
### Heroku  
[Heroku Getting Started with Python](https://devcenter.heroku.com/articles/getting-started-with-python#set-up)      
[Pipenv to Heroku: Easy App Deployment](https://towardsdatascience.com/pipenv-to-heroku-easy-app-deployment-1c60b0e50996) - A guide to using Pipenv to deploy an application from GitHub to Heroku, Apr 13, 2020   
Note: Heroku looks for a requirements.txt file first then installs dependencies from Pipenv’s Pipfile.lock.  
[How to Deploy a Telegram Bot using Heroku for FREE](https://towardsdatascience.com/how-to-deploy-a-telegram-bot-using-heroku-for-free-9436f89575d2) - May 4, 2020   
[Heroku Scheduler add-on](https://elements.heroku.com/addons/scheduler) - Run scheduled tasks every 10 minutes, every hour, or every day.   
[Finding a grocery delivery slot, the smart way](https://towardsdatascience.com/finding-a-grocery-delivery-slot-the-smart-way-f4f0800c4afe) - Using Python, Heroku and Twilio to scrape data from a grocery website’s API and get a text notification when slots become available, Apr 28, 2020      
[Set up a Postgres Database using Heroku](https://towardsdatascience.com/becoming-the-full-stack-data-scientist-part-1-e0d933280b) - Dec 3, 2019  
[How to build your Machine Learning App in 3 simple steps](https://towardsdatascience.com/how-to-build-your-machine-learning-app-in-3-simple-steps-d56ed910355c) - Oct 24, 2019    

[How to Deploy your data science Projects as web apps easily with Python](https://towardsdatascience.com/how-to-deploy-your-data-science-as-web-apps-easily-with-python-955dd462a9b5) - Tutorial + deploying in Heroku — Streamlit revolutionizes and makes deploying web apps more accessible, Dec 15, 2019   

First, make sure you sign up in Heroku. Then, we need to create four files to deploy our app in the cloud: Procfile, config file, requirements and runtime. Now we need to push these new files to our Github repository.
```
git add *
git commit -m “deploying files”
git push

heroku login

heroku create streamlit-medium

git push heroku master

heroku open
```  
Your app will open in a new browser, or you can click on the URL provided. That is it, you can share this URL with anyone, and they will access your application from anywhere.  

[Deploying Panel (Holoviz) dashboards using Heroku Container Registry](https://towardsdatascience.com/deploying-panel-holoviz-dashboards-using-heroku-container-registry-5221eb0538ba) - This post aims to provide a brief guide for deploying Panel apps using Heroku. Apr 29, 2020      

### wxPython cross-platform GUI toolkit for Python  
[wxPython](https://wxpython.org) - Project homepage   

### Pygame  
[Pygame Getting Started](https://www.pygame.org/wiki/GettingStarted) - a wrapper module for Python. It is a set of python functions and classes dedicated to writing video games mainly.  

### General Articles, Tutorials
[Codementor Python Tutorials](https://www.codementor.io/python/tutorial)  
[Google Github - Web Fundamentals](https://github.com/google/WebFundamentals) "Web Fundamentals is a technical documentation center for multi-device web development. Our goal is to build a resource for modern web developers that’s as curated and thorough as developer.android.com or iOS Dev Center."    
[Options for Building Python Web Apps](http://www.opendatascience.com/blog/options-for-building-python-web-apps/) Django and Flask are the most popular options. (4/21/2016)   
[Building Data Products with Python: A Wine Review Website using Django and Bootstrap](https://www.codementor.io/python/tutorial/get-started-with-django-building-recommendation-review-app) 
[Building Data Products with Python: Adding User Management to a Django website](https://www.codementor.io/python/tutorial/build-data-product-django-user-management)    
[Building Data Products with Python: Using Machine Learning to Provide Recommendations](https://www.codementor.io/python/tutorial/build-data-products-django-machine-learning-clustering-user-preferences)     
[Python Apps by Kat Matfield](http://www.katmatfield.com/making/) Gender Decoder, Shelvd, Pocket Accountant, Iteration Metadata, Cocktail Compendium.    

### Longer Resources, Books
[Full Stack Python](http://www.fullstackpython.com/table-of-contents.html)  


### Python, Databases, & APIs
[Marshmallow (Github)](https://github.com/marshmallow-code) Python object serialization and deserialization, lightweight and fluffy. Includes JSON API formatting, SQLAlchemy integration, API creation with Flask+marshmallow. 

[Building a database driven RESTFUL JSON API in Python 3 with Flask Flask-Restful and SQLAlchemy](http://techarena51.com/index.php/buidling-a-database-driven-restful-json-api-in-python-3-with-flask-flask-restful-and-sqlalchemy/)    

[Tutorial Series: How to use Elasticsearch with Python and Django](https://qbox.io/blog/series/elasticsearch-python-django-series)  

### Web Scraping
[PyQuery](https://pythonhosted.org/pyquery/api.html) Make jquery queries on xml documents with python.  
[Selenium](http://selenium-python.readthedocs.io)  
[Scraping Web Pages With jQuery, Node.js and Jsdom](http://liamkaufman.com/blog/2012/03/08/scraping-web-pages-with-jquery-nodejs-and-jsdom/)  

### Django Tutorials
[Official Django Tutorial](https://docs.djangoproject.com/en/1.9/intro/tutorial01/)  
[Hello Web App](https://hellowebapp.com)  
[Django Carrots](https://github.com/ggcarrots/django-carrots) On github  
[Create a simple blog with Django](http://tutorial.djangogirls.org/en/django_start_project/)  
[Tutorial Series: How to use Elasticsearch with Python and Django](https://qbox.io/blog/series/elasticsearch-python-django-series)  
[Starting Django the Right Way](https://jeffknupp.com/blog/2013/12/18/starting-a-django-16-project-the-right-way/) By Jeff Knupp.  

  