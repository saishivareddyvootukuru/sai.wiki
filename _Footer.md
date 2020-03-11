                           LAB ASSIGNMENT - 1

Team Members
1.Vamshi Jakkula
2.Sai Srinivas Vidiyala
3.Sai Shiva Reddy vootukuru

INTRODUCTION
This lab work focuses on basic concepts of python programming, Web Scraping, Natural Language Processing and building various machine learning using Python in-inbuilt libraries like numpy, pandas and sklearn.

OBJECTIVE
To implement the below tasks:  1.String Operations using python
                               2.Lists, Tuples, Sets, and Dictionaries
                               3.Inheritance
                               4.Web Scraping 
                               5.Naive Bayes, SVM, and KNN implementation
                               6.K-Means Clustering
                               7.Implementing Natural Language Processing
                               8.Multiple Linear Regression

REQUIREMENTS
1.PyCharm IDE
2.Python 3
3.Anaconda Interpreter

WORKFLOW:
Task-1: Given a collection of integers that might contain duplicates, nums, return all possible subsets. Do not include null subset.

Approach:
1.First Import the Itertools
2.Define findsubsets function to find the subsets of a given set.
3.Take Input from the console and stored in the variable A and create an empty list s.
4.Append all the values from A with eliminating spaces.
5.Declare the Empty list
6.Declare l length of the list which is used to determine n value
7.By Using the for loop we get a list as output and stored the list in the variable result.
8.We get duplicates also in this list.So using append function we will remove the duplicates.
9.By using the pop function we eliminate the empty set present in the list
10.Final result is printed.

CODE:




OUTPUT:


Task-2: Concatenate two dictionaries and sort the concatenated dictionary by value

Approach:
1.Create Two dictionaries
2.Concatenate two dictionaries using the update keyword and print the Concatenated Dictionary.
3.Sort the dictionary by using the keys and store the Sorted dictionary in the variable Sorted_Dictionary.
4.print the sorted_Dictionary.

CODE:




OUTPUT:



Task-3:python  program  to  create  any  one  of  the  following  management systems. 1. Airline   Booking   Reservation   System   (e.g.   classes   Flight,  Person, Employee,   Passenger etc.)2. Library Management System(eg: Student, Book, Faculty, Department etc.)(Use class, Inheritance, Method Overriding concepts)

Approach:
1.create class flight.Define and print flight name and flight number.
2.create class Employee.Define and print employee id, employee name, employee age, and employee gender.
3.create class passenger. Enter the details of the passenger during runtime.
4.create class luggage which contains the details of the checkin baggage.
5.create class fare. Here we use Inheritance concept so that we the total fare of the passenger.
6.create class Ticket. We use inheritance here so that the passenger can select the Class in which he/she will travel 
  along with fare on the selected class.


CODE:
  


OUTPUT:



TASK-4: Go to https://catalog.umkc.edu/course-offerings/graduate/comp-sci/and fetch the course name and overview of course.

Approach:
1.Import Beautifulsoup from bs4.
2.Import requests
3.Get the URL from the requests and stored in the variable.
4.The text which is present in the URL is parsed by using htm.parser
5.from the soup find all the occurances and store those in an variable.
6.print all the occurances.

CODE:



OUTPUT:




 








