Welcome to Python Lab Assignment #1 Wiki Page!  
  
# AUTHOR   
The wiki page gives the documented picture of Lab Assignment #1 submitted by **SATYA SAI DEEPTHI KATTA (ID: 21)**, a graduate student majoring in Computer Science at University of Missouri Kansas City. The lab assignment carried out under Python and Deep Learning course(CS5590) taught by Dr. Yungyug Lee along with Rashmi, Saria and Vijaya Yeruva.   

# OBJECTIVE   
The main aim of the lab work is to create an exposure to some basic concepts in Python language like:   
	Lists
	Conditional Statements
	Loops …   
The assignment is divided into four tasks which focuses to make one familiar with basic python concepts listed above.   
•	To validate password with specified requirements.   
•	To print middle words of given sentence along with printing longest word of sentence and to reverse given sentence.   
•	To print triple which sum to zero in given list.  
•	To print list of students who have common classes in Python and Web and print list of students who are not common in both classes.     
# FEATURES   
The features involved in each task are documented below.   
**Task 1:**  
**_Validate Password_**   
In any web application the user needs to login using a valid password. For the UMKC Web application, the following are requirements for valid password.  
a) password length must be between 6 and 16 characters long.  
b) it should have at least one numeric value.   
c) password should contain a special character in the list of $, @, !, *  
d) password should contain at least one upper and lower case letter.   
The task to python function using loops to set a valid password for user login.   
**Task 2:**   
**_Printing form Sentence_**     
The task to write a python function which gives takes input sentence from user and prints  
-	middle words of given sentence  
-	longest word among all the listed words in sentence  
-	reversed sentence with all characters from left to right.     
  
**Task 3:**  
**_Triplet sum to zero_**  
This task finds triplets whose sum will be zero from the list of numbers given by the user.    
**Task 4:**    
**_Printing common and uncommon lists_**     
The scenario comprises of two lists of students attending two classes namely Python and Web. The task to find the common students attending both the classes and print them in a list. Along with this, a separate list needs to printed displaying the students who don’t attend both the classes.   
# CONFIGURATION   
For executing the tasks given in the lab assignment, advanced version of Python 3.6.4 is used and the code is built in PYCHARM Software.   

# INPUT/OUTPUT SCREENSHOTS  
**Task 1:**   
For UMKC web application, the password should meet some requirements to be accepted. A desired password is entered by the user and code iterates itself until the desired password meets the requirements of the valid password and prints it if it is a success.   
The screenshot shows the input being entered by the user in green and the modifications are given. The output is shown with a Success message and printing the valid password which meets the given details.   
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/input_output/q1_output.PNG)     
**Task 2:**  
Here, a sentence is taken from the user as input. Three different outputs are printed by running a single function.   
	Firstly, to print the middle word of the sentence if it has odd number of words and to print to middle words if it has even number of words in a sentence.   
	The second output is to print the longest word among all the words in the given sentence.   
	Finally, to print a reversed sentence is printed reversing all the words of the given sentence while keeping the sentence structure as given.   
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/input_output/q2_output_a.PNG)     
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/input_output/q2_output_b.PNG)     
**Task 3:**  
This task takes input a list of numbers separated by “,”. List of numbers who sum gives a zero are printed as output.   
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/input_output/q3_output.PNG)   
**Task 4:**   
Python and Web classes student list are given as an input for this task. The output comprises of two lists.   
	One of them printing the list of students who have common classes in both the courses mentioned.   
	While the other list is to print remaining students who does not have any common between the courses.  
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/input_output/q4_output.PNG)   
 
# IMPLEMENTATION & CODE SNIPPET   
# Task 1:  
Python code to validate a password starts with initializing special characters given in the requirements i.e., [$, @, !, *] . Then a Boolean return value is given value True. Now a function is written to set a valid password for UMKC Web application.   
   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/pswd1.PNG)     
  
The python function pswd_chk() validates the user desired input password by iterating a while loop which checks for return value. If return value is true, then the loop is executed asking the user for a desired input.    
Now, if else statements are used to check for the requirements namely, at least one uppercase, numeric value, and length of password should be in range of 6-16, mostly importantly containing one of the special characters stated.  
If all the conditions are satisfied, a success message is printed by breaking the while loop. The function returns a print statement with the valid password best suited for the application.    
   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/pswd2.PNG)     
  
# Task 2:
This task import system specification library as the input is taken from the user using built-in function input(). The python function to print the listed output of the task are written in the function defining revlongmiddleSen() with a input parameter of sentence given by the user.   
  

![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/sent1.PNG)   
  
In revlongmiddleSen(), firstly words in a sentence are separated into list form by splitting them using space between them. Total word count of the sentence is stored in str_len.   
To find middle words, a middle parameter is considered which calculates float value by diving number of words by 2. If condition statements is used to print the middle words of the sentence if the words are odd, while else condition is executed if the words are even.   
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/sent2.PNG)   
  
For printing the longest word of the sentence, a for is iterated taking the length of each word and storing them in two different parameters. Here, pivot is used to store the length of the word being iterated. While long_str stores the value of the longest word value and keep changing it if it encounters longer word length than one being stored.    
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/sent3.PNG)   
  
To reverse a word is done by using word[::-1], prints the words right to left. In the code .join() is used for combing all the words and making them into a sentence leaving space between the reversed words.   
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/sent4.PNG)    
  
# Task 3:   
The user defined list of numbers is given using a separator (,) as input for the task. A parameter ‘n’ stores the value of total number of words given. A python function tripletsumzero() inputting parameters of the user defined list along with number count.   
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/triplet1.PNG)    
  
In tripletsumzero() function, firstly found variable is initialized to False Boolean value.  
Then the list given by user is sorted into an array.  
Now a loop is run from 0 to n-2 elements, initializing the index variables representing left and right.  
A while loop is considered to run a decision is left is less than right.   
Inside a loop, sum of the elements is calculated which are present in left, right and ‘i’th position.   
	If the sum is zero then counter increments left list and decrements right counter and found value is turned to True, printing the triplets.   
	If the sum is less than zero then left value counter is incremented and the right value remains the same.  
	If the sum is greater than zero then the right counter is decremented while the left value remains unchanged.   
If there is no triplet found in the list given, then the ‘found’ value remains constant throughout the loop i.e. False, so if loop at the end of function is iterated printing ‘No Triplet Found whose Sum is Zero’.  
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/triplet%202.PNG)   
  
# Task 4:   
List of students enrolled in the courses Python and Wed Application are given as input to the task. A function common() with input parameters of Python and Web students list is developed to find out the common students enrolled in both the classes. Whereas not_common() function is defined with same input parameters to find and print the list of students who don’t have classes in common.   
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/com_list.PNG)   
   
Two loops are used to build common() function and the names of all common students is stored in a list name ‘result’. Every element in Python list is compared with every element of Web list, if a match is found then the name is appended to result list and printed at the end.   
   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/com_list2.PNG)   
  
Not_common() is designed using the same concept of using two loops and storing the result as a list. But instead of comparing and finding same elements of list, non-common elements are appended into the result1 list. 
In the first loop, Python list is iterated against Web then the non-common student’s names from python are stored in result1. In the second loop, Web list is iterated against  Python and the students names from Web list are appended to the list of students already containing in result1.   
  
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/code%20snippets/com_list3.PNG)    
  
# DEPLOYMENT  
For this assignment, all the code is deployed on PYCHARM software saving all the program files in .py format. The console window is used for giving the inputs and for getting the outputs from the code.  
**Task 1 Deployment:**  
Step1: Insert user desired password    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/deployment/q1_dpy1.PNG)   
Step 2: Modify the password based on the changes specified    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/deployment/q1_dpy2.PNG)    
Step 3: Changes need to be made until a success note appears on console window.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/deployment/q1_dpy3.PNG)   
**Task 2 Deployment:**  
Step 1: User defined sentence is given as input.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/deployment/q2_dpy1.PNG)   
Step 2: The output for middle words, longest word and reversed sentence is displayed in console window.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/deployment/q2_dpy2.PNG)     
**Task 3 Deployment:**   
Step 1: Input the list of numbers separated by commas.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/deployment/q3_dpy1.PNG)     
Step 2: Result displaying triplet which sum to zero is taken as output.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/deployment/q3_dpy2.PNG)   
**Task 4 Deployment:**  
Step: As the input list is inbuilt in the code, the output is displayed in console printing output results along with given input.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB1/Screenshots/deployment/q4-dpy.PNG)   
# LIMITATIONS  
The provided code meets all the requirements of the tasks given. But few limitations of the code are listed below:    
	In Task 3, code doesn’t accept any float or double values and gives the triplet list only for integer values.   
	In the final task, the input cannot be changed by user, a fixed list of students enrolled needs to be maintained all along the program to give the result.   
# REFERENCES   
[stackoverflow-password check](https://stackoverflow.com/questions/41117733/validation-a-password-python)   
[stackoverflow-longest word](https://stackoverflow.com/questions/32833575/how-to-find-the-longest-word-in-python)   
[geekforgeeks-reverse word](https://www.geeksforgeeks.org/python-reverse-word-sentence/)   
[geekforgeeks-triplet sum zero](https://www.geeksforgeeks.org/find-triplets-array-whose-sum-equal-zero/)   
[stackoverflow-string compare](https://stackoverflow.com/questions/2864842/common-elements-comparison-between-2-lists)  
