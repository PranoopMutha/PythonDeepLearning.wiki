**Pranoop Mutha. Class Id: 23**
<br>
**In Class Programming 4:**
In class programming:
1. Follow the instruction below and then report how the performance changed. (apply all at once)
* Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Flatten layer.
* Dropout layer at 20%.
* Fully connected layer with 1024 units and a rectifier activation function.
* Dropout layer at 20%.
* Fully connected layer with 512 units and a rectifier activation function.
* Dropout layer at 20%.
* Fully connected output layer with 10 units and a softmax activation function
Did the performance change?
1. Visualize the graph and loss with TensorBoard
1. Predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not


**ScreenShots:**

**Source Code Model Configuration:**

![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(128).png)

**Epoch 1 of Source Code:**

![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(129).png)

**Epoch 2 of Source Code:**
![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(131).png)

**Accuracy:**
![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(130).png)

**Modified Model Configuration:**

![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(132).png)
<br>
![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(137).png)

**Predicting images of the Test Data:**

**Image - 1**
![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(138).png)

**Image - 2**
![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(139).png)

**Image - 3**
![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(140).png)

**Image - 4**
![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(141).png)

**Result:**
![](https://github.com/PranoopMutha/PythonDeepLearning/blob/master/ICP/Deep%20Learning%20ICP%204/documentation/Screenshot%20(142).png)

**Summary and Discussion:**

<p>Initially, we were given a model as a source code. Next we were given to modify that model adding some convolutional layers and drop out layer at each level and some fully connected layers at the end. We were asked to check if there is any performance change. Initally, we got an accuracy of 51%, but after adding so many layers, the accuracy dropped down to 46%. I thought it would increase the accuracy. But the result was not expected.  </p>

<p> On the second hand, we tested the test images whether it was predicting accurately or not. It has given the correct results. </p> 

**Source Code:** [Click here for Source Code](https://github.com/PranoopMutha/PythonDeepLearning/tree/master/ICP/Deep%20Learning%20ICP%204/source)

**Video Link:** 
