#### Basic variable manipulation and math  
* TensorFlow programs are usually structured into a construction phase and an execution phase.  
* construction phase: assembles variables, etc. into a graph  
* execution phase: uses a session to execute ops in the graph  

```
    #Set up an interactive session within python  
    tf.InteractiveSession()    

    ta = tf.zeros((2,2))  
    print(ta.eval())   # to see values in the matrix, use eval()  

    a = tf.constant(5.0)  
    b = tf.constant(6.0)   
    c = a * b  
    with tf.Session() as sess:  
        print(sess.run(c))  
        print(c.eval())  
```
