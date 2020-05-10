**Python and Deep learning programming LAB-2**

**Team members**

Haritha Bheemineni CLASS ID: 8

Satya Anusha Pratipati CLASS ID: 18

Yamini Dontireddy CLASS ID: 28

## **Introduction**
This report is about python and Deep Learning basic concepts

## **Objective :**
The main objective of this lab assignment is get handsome experience on Keras library by using neural networks like LSTM, CNN and also machine learning algorithms like Logistic regression and Linear regression.

## **Task-1 : Implementing linear regression**
Work flow : The dataset we used is Boston housing data set. It contains around 500 records with 14 columns. The first 13 columns are chosen as features and the last column 'medv' is given as target. Keras sequential model is constructed with train data 70 % and test data 30%. Initially we have used batch size as 64,Optimizer function as SGD(),activation function as sigmoid and learning rate as 0.1.

![Task1output](https://github.com/harithab22/Python-and-Deep-Learning/raw/master/LAB2/Documentation/Task1.a_output/Screenshot%20(74).png)

B.## **Tesnorboard graphs**
![](https://github.com/harithab22/Python-and-Deep-Learning/raw/master/LAB2/Documentation/Task1.a_output/Screenshot%20(75).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.a_output/Screenshot%20(76).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.a_output/Screenshot%20(77).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.a_output/Screenshot%20(78).png)

**Changing Optimizer function from SGD to Adam**
Loss increased drastically and Accuracy decreased
![](https://github.com/harithab22/Python-and-Deep-Learning/raw/master/LAB2/Documentation/Task1.b_output/ActivationfunctionusingAdam/Screenshot%20(89).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/ActivationfunctionusingAdam/Screenshot%20(90).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/ActivationfunctionusingAdam/Screenshot%20(91).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/ActivationfunctionusingAdam/Screenshot%20(92).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/ActivationfunctionusingAdam/Screenshot%20(93).png)
**Batchsize increased from 64 to 256** ,loss slightly increased
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/batchsize/Screenshot%20(84).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/batchsize/Screenshot%20(85).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/batchsize/Screenshot%20(86).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/batchsize/Screenshot%20(87).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/batchsize/Screenshot%20(88).png)
**Learning rate changed from 0.1 to 0.01** ,Loss slightly increased
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/Lrchangedto0.01/Screenshot%20(79).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/Lrchangedto0.01/Screenshot%20(80).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/Lrchangedto0.01/Screenshot%20(81).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/Lrchangedto0.01/Screenshot%20(82).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/Lrchangedto0.01/Screenshot%20(83).png)

**Activation function changed from sigmoid to Tanh**,Loss increased drastically
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/Activationfunctiontotanh/Screenshot%20(94).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/Activationfunctiontotanh/Screenshot%20(95).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/Activationfunctiontotanh/Screenshot%20(96).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/Activationfunctiontotanh/Screenshot%20(97).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task1.b_output/Activationfunctiontotanh/Screenshot%20(98).png)
2. Implementing Logistic Regression
** Work flow** : The dataset we used is heart dataset. This heart dataset contains 300 records with 14 columns. Last columns is given as target and the remaining columns are given as features. Before giving to the model, the data is normalized between [0,1]. Later on, categorical data is converted into numerical data. Keras sequential model is created with train data 75% and test data 25%. We added four layers with activation functions as relu, tanh, relu, softmax. The optimizer we used for this model is Adam's optimizer with learning rate and epochs as 0.01 and 100 respectively.
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.b_output/Screenshot%20(49).png)

**B. Plots for Loss and Accuracy using Tensorboard**
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.b_output/Screenshot%20(50).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.b_output/Screenshot%20(51).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.b_output/Screenshot%20(52).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.b_output/Screenshot%20(53).png)

C.**Activation function changed from Softmax to sigmoid**,Accuracy got decreased and Loss increased
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/Activationchangedtosigmoid/Screenshot%20(58).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/Activationchangedtosigmoid/Screenshot%20(59).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/Activationchangedtosigmoid/Screenshot%20(60).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/Activationchangedtosigmoid/Screenshot%20(61).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/Activationchangedtosigmoid/Screenshot%20(62).png)


**Epoch number changed from 100 to 50**,Accuracy got decreased and Loss increased
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/Epochchangedfrom100to50/Screenshot%20(64).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/Epochchangedfrom100to50/Screenshot%20(65).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/Epochchangedfrom100to50/Screenshot%20(66).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/Epochchangedfrom100to50/Screenshot%20(67).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/Epochchangedfrom100to50/Screenshot%20(68).png)

**Optimizer function changed from Adam to SGD**,Accuracy got decreased and Loss increased

![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/OptimizerchangedfromAdamtoSGD/Screenshot%20(69).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/OptimizerchangedfromAdamtoSGD/Screenshot%20(70).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/OptimizerchangedfromAdamtoSGD/Screenshot%20(71).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/OptimizerchangedfromAdamtoSGD/Screenshot%20(72).png)
![](https://github.com/harithab22/Python-and-Deep-Learning/blob/master/LAB2/Documentation/Task2.c_output/OptimizerchangedfromAdamtoSGD/Screenshot%20(73).png)

**3.: Implementing image Classification using CNN model.**
**Approach**
1. We have selected monkey species dataset.
2. Dataset contains images in the training folder and validation folder.
3. We have loaded the training dataset and the validation dataset into the dataframe, they are tokenized and stemmed with Snowball-Stemmer after removing the stopwords.
4. Both the datasets after preprocessing are stored in the dictionary.
5. words are converted into the vectors after tokenizing.
6. CNN model is created using the basic model and then we have used softmax as the activation function for the last layer. optimizer: Adam() batch size: 256 . Model is evaluated for accuracy and is saved finally.

![](https://raw.githubusercontent.com/sindhusha-t/Python-Programming/master/LAB-2%20without%20datasets/Screenshots/Task-6/loss%20and%20accuracy.png)



 





