# DEEP LEARNING LAB 2 
### TEAM ID : 19 

**Member 1 :** Rajiv Varma Chithari Amaravathi

class ID :4

**Member 2 :** Aravind Sheri

class ID :31

## Question 1 :

**INTRODUCTION:**
CNN is a type of advanced artificial neural network which differs from regular neural networks in terms of the flow of signals between neurons. The four main steps involved CNN are convolution, subsampling, activation and full connectedness.

**Objective:**
To implement the Text classification with CNN model data set and generate a graph in tensorboard each time by changing the parameters like learning rate, training epochs , number of steps and observe the results.

**Methods:** 
1.Text Classification with CNN model using 

**Workflow:**
1.Reading the data set.

2.Defining the different parameters such as HyperParameters, Training Parameters and others if necessary.

3.Building the vocabulary and shuffling the data randomly.

4.Spliting the data into train and test set 

5. Training the model and calculating accuracy,loss.

6.Generating a graph.

**Dataset :** Artificial Intelligence Dataset.

**Parameters:**

• embedding_size
• num_filters
• Batch_size
• num_epochs
• dropout_keep_prob

**Evaluation and Discussion:**

Used the Artificial Intelligence dataset and executed using AdaDelta Optimizer and also trying out different combinations of the parameters and generated a graph.


**Code : **


![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/Code_CNN1.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/Code_CNN2.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/Code_train1.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/Code_train2.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/Code_train3.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/Code_train4.PNG)

**OUTPUT :**

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/Output_Set-1.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/Output_Set-2.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/Output_Set-3.PNG)


**GRAPH:**
![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/CNN_TextClassification_Graph.PNG)


# Question 2:


**INTRODUCTION:**
A recurrent neural network (RNN) is a class of artificial neural network where connections between nodes form a directed graph in a sequence. This allows it to exhibit dynamic temporal behavior for a time sequence. It has several variants including LSTMs, GRUs and Bidirectional RNNs

**Objective:**
To implement the Text classification with RNN model data set and generate a graph in tensorboard each time by changing the parameters like learning rate, training_iters, display_step and observe the results.

**Methods:** 

1.Text Classification with RNN using Tensorflow.

**Workflow:**

1.Reading the data set for training.

2.Defining the different parameters such as HyperParameters.

3.Giving the Graph input and calculating weights and biases.

4.Defining the RNN model by passing weights, biases and Graph input. 

5. Calculating the loss and using one of the Optimizers.

6.Evaluating the model by predicting and also computing accuracy.

7.Generating a Graph.
 
**Dataset :**

Used the Artificial Intelligence dataset.

**Parameters:**

• Learning Rate

• Traning_iterations

• display_step

• n_input

• n_hidden


**Evaluation and Discussion:**
Used the Artificial Intelligence dataset and executed using AdaDeltaOptimizer and generated a graph.

**Code :** 
rnn

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/RNN/Code_RNN-1.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/RNN/Code_RNN-2.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/RNN/Code_RNN-3.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/RNN/Code_RNN-4.PNG)
**OUTPUT :**
![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/RNN/RNN_Output-Set1.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/RNN/RNN_Output-Set2.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/RNN/RNN_Output-Set3.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/RNN/RNN_Text_Classification_Graph.PNG)


# Question 3:

**INTRODUCTION:**

A CNN will learn to recognize patterns across space. It will learn to recognize components of an image (e.g., lines, curves, etc.) and then learn to combine these components to recognize larger structures (e.g., faces, objects, etc.) and RNN will similarly learn to recognize patterns across time.
Difference between CNN and RNN :

**CNN:**
1.	CNN take a fixed size input and generate fixed-size outputs.
2.	CNN is a type of feed-forward artificial neural network - are variations of multilayer perceptrons which are designed to use minimal amounts of preprocessing.
3.	CNNs use connectivity pattern between its neurons is inspired by the organization of the animal visual cortex, whose individual neurons are arranged in such a way that they respond to overlapping regions tiling the visual field.
4.	CNNs are ideal for images and videos processing.

**RNN:**
1.	RNN can handle arbitrary input/output lengths.
2.	RNN unlike feedforward neural networks - can use their internal memory to process arbitrary sequences of inputs.
3.	Recurrent neural networks use time-series information. I.e. what I spoke last will impact what I will speak text.
4.	RNNs are ideal for text and speech analysis.



**Objective:**

Compare the results of CNN and RNN/LSTM models for the text classification (same dataset for 2 models to compare) and explain which model would be the best one.



**Evaluation and Discussion :**

After running both the models with different Optimizers and learning rates. We Obtained  the results shown below.
CNN would preferably the best model.

**EXCEL SHEET**
https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN/CNN_RNN_Comparisions.xlsx

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/Screenshot%20(52).png)

# Question 4:
**INTRODUCTION:**

Convolutional Neural Networks are a form of Feedforward Neural Networks.The first part consists of Convolutional and max-pooling layers which act as the feature extractor. The second part consists of the fully connected layer which performs non-linear transformations of the extracted features and acts as the classifier.

**Objective:**

To implement the Image classification with CNN model data set and generate a graph in tensorboard. each time by changing the parameters like learning rate, training epochs , number of steps and observe the results.

**Methods:** 

1.Image Classification with CNN model using any one of the optimizers. 

**Workflow:**

1.Reading the data set.

2. Conv2d is used to perform the convolution operation which is the initial step of the image classification. 

3.Maxpooling which is used for pooling operation.

4.Reshaping the images. 

5. Calculating probabilities ,cross entropy and training it using the Optimizer.

6.Generating a graph.

**Dataset:**
Used the flowers-recognition image dataset.

**Parameters:**

• Strides

• Bias_Variable 

• Weight_Variable

• Batch_size

• dropout_keep_prob


**Evaluation and Discussion:**
Used the Flower Recognition dataset and executed using AdaGradOptimizer and generated a graph.





**CODE :******
![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN_Image_Classification/Image_CNN_Code1.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN_Image_Classification/Image_CNN_Code2.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN_Image_Classification/Output-Set1.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN_Image_Classification/Output-Set2.PNG)

**GRAPH : **

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab2_deep_learning/document/CNN_Image_Classification/Graph_CNN_Image_Classification.PNG)