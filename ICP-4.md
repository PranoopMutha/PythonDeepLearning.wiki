**NAME: MUTHA, NAGA VENKATA SATYA PRANOOP** <br>
**CLASS ID: 23**

<hr><hr>

**In class programming:**
1. Implementing Naïve Bayes method using scikit-learn library
   Use iris dataset available in https://umkc.box.com/s/pm3cebmhxpnczi6h87k2lwwiwdvtxyk8
   Use cross validation to create training and testing part
   Evaluate the model on testing part

1. Implement linear SVM method using scikit library. Use the same dataset above. Which algorithm you got better accuracy? 
   Can you justify why?

1. Use the SVM with RBF kernel on the same dataset. How the result changed?

<hr>

**Introduction:**
<p>In machine learning, before running any algorithm, we need to divide our data into training and testing data. If possible we can divide it into training, validation and testing data also. Suppose, we trained a model, now we need to know how far it is performing well, when a new set of data comes in. Here comes two issues:</p>

**Under-fitting:** 
<p>The condition when learning algorithm could not learn the correlations between attributes of data set properly then it is known as under-fitting of the model. Our model misses the trends or patterns in the data and could not generalize well for the training set.</p>

**Over-fitting:**
<p>The condition when learning algorithm tries to remember all the examples from training set ( rote learning ) is known as over-fitting of the model. This happens when there are lot of features in our model or our model is too complex.</p>

**Train/Test Splitting:**
<p> If we train our model on some data and later measure the the performance of our model with same data then it is known as **training accuracy**. If we try to maximize our training accuracy then the result can be a complex model which can **over-fit** our training data. If we train our model on one data set ( training data set ) and test the performance of our model in another data set ( testing data set ) then the measure of performance using test data set is known as **testing accuracy.** This is a better estimate than training accuracy.
</p>

* Test/train splitting of data set helps us to prevent these two diseases of machine learning algorithms.

**Drawback of Train/Test split:**
<p> It provides high variance estimate since changing which observations or examples happens to be in testing data set can significantly change testing accuracy. </p>

* So, what exactly is happening is that, when we are trying to train the data, the whole data set is not trained. Due to that, the results do vary, some times go worse too.

* This is where the cross validation comes to play. What it does is, it also splits the data set into equal partitions, say if there are 150 readings, it splits to 5 partitions, takes one part for the testing (say part 1) and the rest of the part for training. Then, for the next time it takes another part for testing (say part 2) and the rest of the part for training. In this way it uses the whole data set for training and testing. Then takes the average of all the results, leading to the final result. The most famous one is K-fold cross validation, where it splits data into K-equal partitions, use one of the fold as the testing set and union of remaining sets as training set. Then we calculate the testing accuracy of our model. We repeat the process of choosing train and test from different folds, and calculating training error K-times(number of folds). Then we use average training accuracy as the estimate. </p>

**Code Snippets and Output:**

**Naive Bayes with K-fold cross validation:**

![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/ICP%204/documentation/naive%20bayes%20code.JPG)

![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/ICP%204/documentation/Naive%20bayes%20output.png)

* Here, we got **95.26% accuracy for the Naive Bayes**.

**Linear SVM with K-fold cross validation:**

![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/ICP%204/documentation/svm%20linear%20code.JPG)

![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/ICP%204/documentation/svm%20linear%20output.png)

* Here, we got **95.2% accuracy for the Linear SVM**.

**SVM using RBF kernel with K-fold cross validation:**

![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/ICP%204/documentation/svm%20rbf%20code.JPG)

![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/ICP%204/documentation/svm%20rbf%20kernel%20output.png)

* Here, we got **95.6% accuracy for the Linear SVM**.

<hr>

**Source Code:** [Click here for ICP 4 Source Code](https://github.com/PranoopMutha/PythonDeepLearning/tree/master/ICP/ICP%204/source)

<hr>

**References:**

* https://medium.com/@rabinpoudyal1995/train-test-split-and-cross-validation-in-python-434ecba10909

* https://www.analyticsvidhya.com/blog/2018/05/improve-model-performance-cross-validation-in-python-r/

* https://stackoverflow.com/questions/16379313/how-to-use-the-a-k-fold-cross-validation-in-scikit-with-naive-bayes-classifier-a

* https://scikit-learn.org/stable/auto_examples/svm/plot_iris.html

* https://www.kaggle.com/fabianobizarro/iris-classification


