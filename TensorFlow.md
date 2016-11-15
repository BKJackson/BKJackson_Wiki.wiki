#### Basic variable manipulation and math  
* TensorFlow programs are usually structured into a construction phase and an execution phase.  
* construction phase: assembles variables, etc. into a graph  
* execution phase: uses a session to execute ops in the graph  

```
    # Set up an interactive session within python  
    tf.InteractiveSession()    

    ta = tf.zeros((2,2))  
    print(ta.eval())   # to see values in the matrix, use eval()  

    # Add two numbers and print the results
    a = tf.constant(5.0)  
    b = tf.constant(6.0)   
    c = a * b  
    with tf.Session() as sess:  
        print(sess.run(c))  
        print(c.eval())  

    # Create a counter  
    state = tf.Variable(0, name="counter")
    new_value = tf.add(state, tf.constant(1))  
    update = tf.assign(state, new_value)  
    with tf.Session() as sess:  
        sess.run(tf.initialize_all_variables())  
        print(sess.run(state))  
        for _ in range(3)):   
            sess.run(update)  
            print(sess.run(state))  
```
