
## Pytest  
[pytest](https://docs.pytest.org/en/latest/) - Helps you write better programs. The pytest framework makes it easy to write small tests, yet scales to support complex functional testing for applications and libraries.   
[Pytest - Getting Started](https://docs.pytest.org/en/latest/getting-started.html#getstarted)  
[Pytest Good Integration Practices](https://docs.pytest.org/en/latest/goodpractices.html) - Includes handy instructions for pip install, setup.py, etc.   

pytest will run all files of the form test_*.py or *_test.py in the current directory and its subdirectories. More generally, it follows [standard test discovery rules](https://docs.pytest.org/en/latest/goodpractices.html#test-discovery).  

[pytest unittest.TestCase Support](https://docs.pytest.org/en/latest/unittest.html#unittest-testcase)   
pytest supports running Python unittest-based tests out of the box. It’s meant for leveraging existing unittest-based test suites to use pytest as a test runner and also allow to incrementally adapt the test suite to take full advantage of pytest’s features.  

To run an existing unittest-style test suite using pytest, type:  
```
pytest tests
```  

## tox 
[Pytest & tox good practices](https://docs.pytest.org/en/latest/goodpractices.html#tox)