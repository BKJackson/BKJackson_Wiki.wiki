#### Basic variable manipulation and math

    ta = tf.zeros((2,2))  
    print(ta.eval())   # to see values in the matrix, use eval()  

    a = tf.constant(5.0)  
    b = tf.constant(6.0)   
    c = a * b  

    with tf.Session() as sess:  
        print(sess.run(c))  
        print(c.eval())  

