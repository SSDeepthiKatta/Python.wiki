Welcome to Wiki page of Lab Assignment 3!
# AUTHOR
This wiki page is a part of Lab Assignment #3 submitted by SATYA SAI DEEPTHI KATTA (ID: 21), a graduate student majoring in computer science at University of Missouri Kansas City. The lab assignment carried out under Python and Deep Learning course(CS5590) taught by Dr. Yungyug Lee along with Rashmi, Saira and Vijaya Yeruva.    

# OBJECTIVE   
The main aim of the lab work is to create an exposure to some concepts in Python language like:   
	Linear Discriminant Analysis   
	Support Vector Machine: linear and rbf kernel   
	K – nearest neighbor’s algorithm   
	Concepts of Lemmatization, Bi grams etc   
The assignment is divided into four tasks which focuses to make one familiar with the python concepts listed above.   
•	To plot Linear Discriminant Analysis on any loaded dataset.   
•	To implement SVM classification using Linear and RBF Kernel.   
•	To read a file and perform operations listed like Lemmatization, Bi-grams etc.   
•	To report the views by varying the K value from 1 to 50.   
# FEATURES   
The features involved in each task are documented below.  
**Task 1:**  
**_LDA on Wine Dataset_**   
The task is to perform the Linear Discriminant analysis on wine dataset by loading the values and give the classification of 3 classes in the dataset. Also to state the convincible differences between logistic regression and linear discrimination analysis.    
   
**Task 2:**  
**_SVM classification on Linear and RBF_**    
The task mainly features the differences between the SVM classifications on any dataset which is split into 20% testing data and 80% training data.     
To apply SVC with Linear Kernel and RBF kernel and report which is better for the dataset taken in the program.   
   
**Task 3:**  
**_NPL Features_**   
This task involves applying NLP features on a input text   
-	to use lemmatization on the words   
-	to apply bi-grams on the text   
-	to print the top five bi-grams mostly repeated in the text  
-	to print the sentences which has top five bi-grams       
   
**Task 4:**  
**_Variation in K Value_**     
This task mainly reports the views on the accuracy of  KNN algorithm by changing the value of K from 1 to 50.  

# CONFIGURATION   
For executing the tasks given in the lab assignment, advanced version of Python 3.6.4 is used and the code is built in PYCHARM Software.   
# INPUT/OUTPUT SCREENSHOTS   
## Task 1:   
The Digits Dataset is taken as input and a prediction model is built with 30%testing data and 70% training data. The output is given as the figure plotting the linear discriminant analysis on the digits dataset.   
 ![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/in-out/output1.PNG)      
**Explanation:**  
Logistic Regression(LR) weights are estimated using maximum likelihood, whereas LDA(Linear Discriminant Analysis) parameters are computed using the estimated mean and variance from the normal distribution.    
•	When the classes are well separated, the parameter estimates for LR model would give unstable results.     
•	If the number of observations is small ad distribution of feature si normal in each class, then LDA gives stable results.    
In the task 1, LR makes no assumptions on the distribution of the explanatory data, LDA has been developed for normally distributed explanatory variables. It is therefore reasonable to expect LDA to give better results in the case when the normality assumptions are fulfilled, but in all other situations LR should be more appropriate.    
## Task 2:   
The digits dataset is given as the input for the task. The data and target are loaded form the digits dataset into the variables and the SVC is applied on Linear and RBF Kernel.     
The accuracy values from the support vector classifications are given as the output.  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/in-out/t2_output.PNG)    
**Explanation:**  
Here in this task, we have considered the randomized linear data with less dataset. Linear kernel is a parametric model whose complexity increases with the increasing of the dataset. Here only 3-dimensional data [0,1,2] is considered. So linear kernel gives more accuracy than RBF(Radial Basis Function) which is basically for non linear problems with larger dimensional datasets.    
## Task 3:   
A text file is given as the input. Different NLP operations are taken as output like lemmatization of the words, getting the bi-grams for the text file, printing  most commonly repeated five bi-grams and finally printing the sentences with commonly repeated top five bi-grams.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/in-out/t3_output.PNG)    
## Task 4:   
The iris dataset is loaded taking its data and responses as input in this task. The output is a figure plotting the accuracy obtained from KNN algorithm for the K value ranging from 1 to 50.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/in-out/t4_output.PNG)   
**Explanation:**  
When the K value increases to higher value, the model is simplest and all test data point will belong to the same class as the majority class. This is under fit with high bias and low variance, so the graph shows lesser accuracy.
When the K value decreases, say K =1 then the resolution is too fine. This is overfit with low bias and high variance, so the graph shows the higher accuracy of 100%.   

# IMPLEMENTATION & CODE SNIPPET
## Task 1:
To implement LDA on a dataset, libraries are imported from scikit-learn. Here digits dataset is loaded as the input and where the variable X takes the data and y takes target from dataset. Target names are loaded as well to names.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t1_code1.PNG)   
Now, a prediction model is designed by splitting the dataset with the training data of 70% and testing data of 30%, so test_size given as 0.30.   
K-neighbors classification is used which fits the model according to the training data and predicts the value with the neighbors given as 5 which is stored in y_pred.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t1_code2.PNG)   
Now, Linear Discriminant Analysis is performed on X-testing data and y- prediction data by transforming in variation to the data collected from digits dataset.   
A figure is plotted which represents 3 regions in red, blue and green showing the linear grouped data of  0,1,2.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t1_code3.PNG)   
   
## Task 2:    
Similar to task, digits dataset is split into 80% training data and 20% testing data by importing the libraries form scikit learn.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t2_code1.PNG)    
For applying support vector classification(SVC) on dataset, kernel is specified as the parameter. Different types of kernel are used in classification. This task involves the differences between the ‘Linear Kernel’ and ‘RBF Kernel’.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t2_code2.PNG)     
The classification is implemented by considering the model from SVM with the specification being Linear or RBF.    
Then model is fit into training co-ordinates and the output prediction is calculated. Accuracy method from the metrics library is used in calculating the difference between the test data and the predicted data.    
   
## Task 3:   
Natural Language Toolkit(nltk) is imported, to get all the functions which helps to perform the functions. Word_tokenize is used in splitting the words either individually or sentence wise. WordNetLemmatizer helps in lemmatizing the words, ngrams is used for getting the bi-grams of the text. ‘lines’ contains all the text present in the text file which is given as the input.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t3_code1.PNG)    
To get all the sentences into a single strings which helps in tokenizing the words separately and also divides sentences separately.    
Lemmatization normally aiming to remove inflectional endings only and to return the base or dictionary form of a word, which is known as lemma.     
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t3_code2.PNG)    
Bi-grams are splitting of words in text file in groups of two, with consecutive words like (one, two), (two, three),(three, four)… Ngrams is considered where ‘n’value can be changes based on type of grams expecting, here n=2 being bi-grams.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t3_code3.PNG)    
For each word, pos tag is attached by using .join() method. The whole string is tokenized into words with their pos tags and FreqDist() gives the frequency of the grams containing in the text file.
Most frequently repeated grams are takes as t_c and top five bi-grams are taken into t_c_f are printed.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t3_code4.PNG)    
To get the top five sentences, text file is tokenized into sentences and then for each sentence bi-grams are generated comparing each with top five commonly repeated bi-grams deduced in the above. If both are a match then they are appended to the final string (f_s).    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t3_code5.PNG)    

## Task 4:   
To implement KNN algorithm, the data is taken from IRIS dataset by importing suitable libraries from scikit learn.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t4_code1.PNG)    
A prediction model is designed with 20% testing data and 80% training data and standardized scalers are imported from scikilearn preprocessing library to normalize the training and testing data of X variable.     
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t4_code2.PNG)    
A for loop takes the variations of k value by changing the n_neighbors in KNeighborsClassifier. The changing K value gives different accuracy values which are plotted in the graph.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/codesnippets/t4_code3.PNG)    

# DEPLOYMENT
For this assignment, all the code is deployed on PYCHARM software saving all the program files in .py format. The console window is used for giving the inputs and for getting the outputs from the code.   
## Task 1 Deployment:   
The input is loading dataset which is given while implementing the code and the output is plot which is shown as a figure.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/Deployment/t1-d.png)    
## Task 2 Deployment:   
The data and target responses are loaded from digits dataset as input. The accuracy values of both the classifications are 
taken from the console window of pycharm software.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/Deployment/t2-d.png)    
## Task 3 Deployment:    
Input text file reads all the lines of text and the opeartions performed on the test like lemmatiation, bi-grams on the text, word frequency of the bi-grams and the listing of top five sentences which contains most commonly repeated top five bi-grams are shown in console window.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/Deployment/t3-d.png)     
## Task 4 Deployment:    
Considered input data is loaded form iris dataset and the figure depicting the accuracy and k value variation is shown as output in the form of a graph.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB3/Documentation/Screenshots/Deployment/t4-d.png)    
  
# LIMITATIONS   
The provided code meets all the requirements of the tasks given. But few limitations of the code are listed below:     
* The limitation commonly observed in all the tasks is the data being loaded from the datasets randomly takes input every time when the task is executed which gives the varied results and accuracy values. But to note that each time the values depicts the same exact conclusion from each execution.    
* In Task 2, limitation is considering the dataset of linear data and performing linear kernel which shows higher accuracy. Instead RBF kernel gives the accurate results for the real time non-linear problems.    
* In Task 3, the input text can be limitation. Here 120KB text file is taken as input which takes execution time of about 5 secs to give the output. In the real-time applications, if the document content is in GB then the computational time would be a challenging task.    
* In Task 4, using higher K value leads to less accuracy but can be used for larger datasets which is different in here where the considered dataset is very less comparably.


# REFERENCES   
[1] http://www.apnorton.com/blog/2016/12/19/Visualizing-Multidimensional-Data-in-Python/   
[2] https://www.kdnuggets.com/2016/06/select-support-vector-machine-kernels.html   
[3] http://stackabuse.com/k-nearest-neighbors-algorithm-in-python-and-scikit-learn/