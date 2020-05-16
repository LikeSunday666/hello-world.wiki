```python
import math
import numpy as np
import h5py
import matplotlib.pyplot as plt
import tensorflow as tf
from tensorflow.python.framework import ops
from tf_utils import load_dataset, random_mini_batches, convert_to_one_hot, predict

%matplotlib inline
np.random.seed(1)
# first step: import all necessary libraries including tensorflow

y_hat = tf.constant(36, name='y_hat')            # Define y_hat constant. Set to 36.
y = tf.constant(39, name='y')                    # Define y. Set to 39

loss = tf.Variable((y - y_hat)**2, name='loss')  # Create a variable for the loss

init = tf.global_variables_initializer()         # When init is run later (session.run(init)),
                                                 # the loss variable will be initialized and ready to be computed
with tf.Session() as session:                    # Create a session and print the output
    session.run(init)                            # Initializes the variables
    print(session.run(loss))                     # Prints the loss

x = tf.placeholder(tf.float32, shape = (...,...), name = "x")   # placeholder that can be used to feed values later 
with tf.Session() as sess:
    sess.run(x+1, feed_dict{x,: "input number"})

tf.nn.sigmoid_cross_entropy_with_logits(logits = ...,  labels = ...) 
# Your code should input z, compute the sigmoid (to get a) and then compute the cross entropy cost JJ.  
# All this can be done using one call to tf.nn.sigmoid_cross_entropy_with_logits, which computes
# −1m∑i=1/m(y(i)logσ(z[2](i))+(1−y(i))log(1−σ(z[2](i)))
# logits -- vector containing z, output of the last linear unit (before the final sigmoid activation)
# labels -- vector of labels y (1 or 0) 

tf.one_hot(labels, depth, axis) 
# convert y labels from 0,1,2,3,4 to vector [1,0,0,0,0], [0,1,0,0,0]...

W1 = tf.get_variable("W1", [25,12288], initializer = tf.contrib.layers.xavier_initializer(seed = 1))
b1 = tf.get_variable("b1", [25,1], initializer = tf.zeros_initializer())
#initilize parameters from tensorflow

tf.reduce_mean(tf.nn.softmax_cross_entropy_with_logits(logits = ..., labels = ...))
#compute cost, note logits and labels are (num examples x num labels) needs to be transposed
```