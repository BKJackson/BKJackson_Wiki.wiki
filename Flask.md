"Flask is an awesome Python web micro-framework" @konukoii  

## Flask docs  
[Flask](http://flask.pocoo.org) - pocoo.org Flask docs main page  

### Setting up a Flask server  
```
$ pip install Flask  
$ touch hello.py
$ open hello.py

from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello World!"

$ FLASK_APP=hello.py flask run  
* Running on http://localhost:5000/  
```  

### Shutting down a Flask server  
[Shutdown The Simple Server](http://flask.pocoo.org/snippets/67/) - Flask snippets. Note: Use GET not POST     
[Stackoverflow: How to stop Flask application without using ctrl-c
](https://stackoverflow.com/questions/15562446/how-to-stop-flask-application-without-using-ctrl-c)   

```
from flask import request

def shutdown_server():
    func = request.environ.get('werkzeug.server.shutdown')
    if func is None:
        raise RuntimeError('Not running with the Werkzeug Server')
    func()

# SHUTDOWN (without ctrl-c)
@APP.route('/shutdown', methods=['GET'])
def shutdown():
    shutdown_server()
    return 'Server shutting down...'

# --- Usage ---
# Option 1: Go to /shutdown in the web page path (as in, <host>:<port>/shutdown)

# Option 2: In webpage template add a button  
<a href="{{ url_for('shutdown') }}"><button>Shutdown server</button></a>  
```


## Tutorials  
* [5-Min Tutorial: Prototyping Web-Apps with Flask](http://konukoii.com/blog/2018/02/08/building-simple-webapps-with-flask-javascript/) - Build a small webapp with flask javascript, and AJAX calls   