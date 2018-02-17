Welcome to Python lab Assignment #2 Wiki page!   
# AUTHOR   
This wiki page is a part of Lab Assignment #2 submitted by SATYA SAI DEEPTHI KATTA (ID: 21), a graduate student majoring in computer science at University of Missouri Kansas City. The lab assignment carried out under Python and Deep Learning course(CS5590) taught by Dr. Yungyug Lee along with Rashmi, Saria and Vijaya Yeruva.    
# OBJECTIVE    
The main aim of the lab work is to create an exposure to some  concepts in Python language like:  
	Sets and Dictionaries   
	Numpy packages   
	Building Management systems   
The assignment is divided into four tasks which focuses to make one familiar with the python concepts listed above.  
•	To print list of books in the given price range.   
•	To perform user specified operations on the contact list.  
•	To create a management system using listed classes.   
•	To display the most frequent value in the vector list.   
# FEATURES   
The features involved in each task are documented below.   
### Task 1:   
**__Price Range Books List__**   
In UMKC book store, a dictionary is available with all the books and their prices. The main feature of the task is to write a program to find the books in the range given by the user.   

### Task 2:   
**_Performing Operations on Contact List_**   
The task is to perform operations on the contact list of the mobile. The operations include   
-	Displaying contact details by searching with name.   
-	Displaying contact details by searching with number.   
-	To edit a contact by name.   
-	Exit the program   
### Task 3:    
**_Create Management System_**     
This task involves building a management system among the list given with all the classes. The management system must have 
-	atleast five classes,   
-	should have _init_ constructor in all the classes,   
-	 the code should show inheritance atleast once and use multiple inheritance.   
-	code should use ‘self’ and should have one super call.    
-	 usage of atleast one private data member in the code.    
-	instances need to be created for all the classes.   
-	code must point out all the features listed above with comments.   
### Task 4:   
**_Printing Frequent Value of List_**   
The simple task to display the most frequently occurring number in the random vector list of 15 numbers ranging from 0 to 20.   

# CONFIGURATION   
For executing the tasks given in the lab assignment, advanced version of Python 3.6.4 is used and the code is built in PYCHARM Software.   
# INPUT/OUTPUT SCREENSHOTS   
## Task 1:   
For this task, a list of books along with their prices are given. The price ranges are given by the user. The list of books with their prices in the given price range is given as output.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Input_output/t1_output.PNG)   
## Task 2:   
This task involves performing operations on the contact list.    
-For displaying contact by name, a name is given by user and the complete details of the name are given like name, number and email as output.    
- For displaying contact by number is similar as above but the input given is a contact number and the output is the result of the contact details linked to the inputted number.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Input_output/t2_output1.PNG)    
To edit the contact by name, the input needs to be given is a name for which number needs to be changed. After inserting the name, new number needs to be given by the user. After successful modification of the number, output displaying the modified number along with all contacts is given on console window.     
The option quits the program by displaying a message.     
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Input_output/t2_output2.PNG)   
## Task 3:   
Traveler’s details are given as the input for the classes, the confirmation printing all the details is given as output for the task using multiple inheritance.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Input_output/t3_output.PNG)    
## Task 4:    
Random vector list is given as the input and the most frequently occurring number in the random list is given as output for this task.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Input_output/t4_output.PNG)    
# IMPLEMENTATION & CODE SNIPPET    
## Task 1:   
A dictionary list of all the books along with the prices are considered in dic_list. First and last values of the range are taken from the user.    
A for loop is used for iterating through the dictionary list items with the limits being the range. Whenever the cost is in between the range, then the book name with its cost is printed.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/code%20snippets/t1_code.PNG)    
## Task 2:    
A contact_list is created which contains all the names, numbers and the email ID of the people in the mobile. 
While loop is used for performing the operations on the contact list.     
If-else conditional statements are used along with for loops for displaying the desired outputs.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/code%20snippets/t2-code1.PNG)   Sel variable is user defined variable for selecting any of the options available. For displaying contact details using name and number applies with the same logic.    
The user given name or number is stored in a variable and the variable is iterated in the loop until it matches with any one of the values on the contact list. If given input matches the value then output prints all the details of the given input from contact list.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/code%20snippets/t2_code2.PNG)   
For editing the number, a contact name is taken as the input and the new number is requested from the user is stored in a new variable. Then the old number is replaced with the new variable number and the modified contact is stored. Finally print statement is given at the end of for loop to display the contact list along with modified contact.
After executing all the selections, break statement stops the execution by getting it out of the while loop.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/code%20snippets/t2_code3.PNG)   
  
## Task 3:   
**Airline Booking Reservation System** is created with five classes namely: Booking, Airlines, Seat, Person, Passenger.   
Booking class is used for booking the ticket either in economy or business class.   
Airlines class is for booking a flight giving its flight number.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/code%20snippets/t3_code1.PNG)   Seat class gives the allocated seat number and the seat letter. While travelers details are taken in the Person class using multiple functions.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/code%20snippets/t3_code2.PNG)   
   
In Person class, a private data member is used “__get_SSN()”, which can’t be accessed in the inherited class.
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/code%20snippets/t3_code3.PNG)   
Passenger class is created using multiple inheritance, above four classes are inherited in this class. Several parameters are given as the input for the passenger to access all the methods from the super classes listed above.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/code%20snippets/t3_code4.PNG)   
While accessing the data member from the Person class in Passenger class, error is displayed showing that attribute couldn’t be found.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/code%20snippets/t3_code5_pm.PNG)   
## Task 4:   
Numpy library is imported into the variable np, random.randint creates the list of numbers with the given ranges for the limit.   
Bincount used for counting number of occurrences of each value in the list and the argmax gives the maximum of the bincount list.
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/code%20snippets/t4_code.PNG)  
# DEPLOYMENT  
For this assignment, all the code is deployed on PYCHARM software saving all the program files in .py format. The console window is used for giving the inputs and for getting the outputs from the code.   
## Task 1 Deployment:   
Step 1: Set the numbers for the price range   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Deployment/t1_deply1.PNG)   
Step 2: Get the output list within the range in the console window.    
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Deployment/t1_deply2.PNG)     
## Task 2 Deployment:   
Step 1: Enter the selection of the operation to be performed. For displaying contact by name, give the input as name.
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Deployment/t2_deply1.PNG)   
Step 2: Get the output in the console. And select any option till using the option 4 to end the program.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Deployment/t2_deply2.PNG)    
## Task 3 Deployment:   
The passenger details are already given as the input in the program, the detailed accessing of the methods is shown in the console window printing the passengers airline booking confirmation.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Deployment/t3_deply.PNG)    
## Task 4 Deployment:   
As the input is generating the random list, the output is directly displayed in the output console.   
![](https://github.com/SSDeepthiKatta/Python/blob/master/LAB2/Documentation/Screenshots/Deployment/t4_deply.PNG)   
  
# LIMITATIONS   
The provided code meets all the requirements of the tasks given. But few limitations of the code are listed below:   
	In Task 2, names given as input needs to be case sensitive and the contact number accepting doesn’t limit to 10 digits.
# REFERENCES   
[codereview](https://codereview.stackexchange.com/questions/127229/program-to-edit-an-address-book-stored-as-a-json-file)
[stackexchange](https://codereview.stackexchange.com/questions/49124/airline-hotel-reservation-system-in-python-follow-up)   
[stackoverflow](https://stackoverflow.com/questions/1518522/python-most-common-element-in-a-list)