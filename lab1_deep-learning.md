Team 19 :
Student1 : Chithari Amaravathi Rajiv Varma
Class id :4 
Student2 : Aravind Sheri
Class id :31


Question 1 :
1. Implement the Logistic Regression with new data set which is not used in classShow the graph in TensorBoardChange the hyperparameter and compare the result

INTRODUCTION:
Logistic regression is another technique borrowed by machine learning from the field of statistics used for binary classification problems.


Objective:
To implement the Logistic Regression with data set and generate a graph in tensorboard each time by changing the parameters like learning rate, training epochs , number of steps and observe the results.


Methods: 
1.Using entropy to minimize error. 

2.Using Different Optimizers

3.Constructing the model using Softmax.


Workflow:
1.Reading the data set.
2.Defining the model 
3.Minimizing the error using cross entropy and start the training.
4.Running the Optimizer and computing Average loss and average cost.
5. Testing the model and calculating accuracy.
6.Generating a graph and changing the hyper parameters to test the model again.


Dataset : 
Used the Diabetes dataset.
Parameters:

• Learning_rate

• Training_epochs

• Batch_size

• Display_step

Evaluation and Discussion:
Used the Diabetes dataset and executed using four different combinations and the respective graph is generated for every combination.
	Code : 

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/q1_code1.jpeg)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/q1_code2.jpeg)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/set1__1.png)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/set1loss.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/set2__1.png)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/Set2Loss.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/set3__1.png)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/set3loss.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/set4__1.png)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/set4loss.PNG)

graph:

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/Graph.PNG)

Conclusion:
By adjusting the parameters, We obtained an accuracy of 92.8 when the learning rate is 0.1 by using logistic regression. If we continue to change, we can attain Higher accuracy and adjust the echoes where the value becomes null.





Question 2:

Implement the Word Embeddings with new data set which is not used in classShow the results in TensorBoardChange the hyperparameter and compare the result

INTRODUCTION:

Word embeddings are a modern approach for representing text in natural language processing. Embedding algorithms like word2vec and GloVe are key to the state-of-the-art results achieved by neural network models on natural language processing problems like machine translation.


Objective:
To implement the Word Embeddings with data set and generate a graph in tensorboard each time by changing the parameters like learning rate, training epochs , number of steps and observe the results.


Approach: 

1.Build Word Counts and Create Word data and Vocab. 

2. Embeddings for input.

3.Trying out Different Optimizers for best results.

4.Cosine Similarities.


Workflow:

1.Reading the data set.

2. Turning the already created Word Data and Vocab into a numpy array.

3. Backtracking at the end of the batch to avoid skipping words.

4.Running the Optimizer and computing Average NCE loss for the batch.

5. Computing Cosine similarity between minibatch examples and all embeddings.

6.Visualizing the results and changing the hyper parameters to test the model again.


Dataset : 
Created a own dataset to implement this task. 

Parameters:

• Learning_rate

• Training_epochs

• Batch_size

• Embedding_Size

• Vocab_size

• Display_step


Evaluation and Discussion:
Used the own dataset and applied different combinations of hyper parameters with different optimizers.

Code :

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/code1.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/code2.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/code3.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/set1Output.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/set1.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/set2-output.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/set2.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/set3Output.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/set3.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/set4Output.PNG)

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/set4.PNG)

graph:

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/word2vec/graph.PNG)

Conclusion:
By adjusting the parameters, we see change in loss every time and words have been processed efficiently.
