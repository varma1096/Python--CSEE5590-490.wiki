Team 19 :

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

![](https://github.com/varma1096/Python--CSEE5590-490/blob/master/lab1%20_%20deep%20learning/screenshots/logistic/Graph.PNG)