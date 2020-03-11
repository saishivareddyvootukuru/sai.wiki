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


Task-5:Pick  any  dataset  from  the  dataset  sheet  in  the  class  sheet  or  online  which includes both numeric and non-numeric features a.  Perform  exploratory  data  analysis  on  the  data  set  andplot  different patterns(like Handling null values, removing the features notcorrelated to the target class, encoding the categorical features, ...) b. Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.

Approach:
1.Import all the libraries required.
2.Read the csv file which has both numeric data and non-numeric data
3.Check the non numeric data from the given data
4.Using laberal encoder to conver non-numeric data to numeric data
5.Fill the null values with the mean value by adding data.
6.Dropping the prediction value and use the build in function for splitting the train data.
7.Apply Navi Bayes classifier, K-neighbour classifier and SVM classifier

CODE:


OUTPUT:


Task-6:Choose  any  dataset  of  your  choice.  Apply  K-means  on  the  dataset  and visualize the clusters using matplotlib or seaborn.a. Report which K is the best using the elbow method.b.  Evaluate  with  silhouette  score  or  other  scores  relevant  for  unsupervised approaches (before applying clustering cleanthe data set with the EDA learned in the class)

Approach:
1.Import all the libraries which are required.
2.Read the dataset from the csv file
3.preprocess the data and plot the graph.
4.Use the elbow methods to know the number of clusters
5.Apply the k-means and silhouette score
6.plot the graph and using using elbow method to title.
7.No.of clusters for label and wcss and show the output.


CODE:





OUTPUT:



Task-7
Write a program in which take an Input file, use the simple approach below to summarize a text file:Link to input file: https://umkc.box.com/s/7by0f4540cdbdp3pm60h5fxxffefsvrwa. Read the data from a file.b. Tokenize the text into words and apply lemmatization technique on each word.c. Find all the trigrams for the words.d. Extract the top 10 of the most repeated trigrams based on their count.e. Go through the text in the file.f. Find all the sentences with the most repeated tri-grams.g. Extract those sentences and concatenate.h. Print the concatenated result.

Approach:
1.Import all the required libraries
2.Read the text from the URL
3.Assign the parsed webpage the kill all the script and style elements and get the file then store the file.
4.perform word tokenization and apply lemmatization technique on the each word.
5.performing Trigram  on the lemmatization output.
6.Fetching the top 10 trigrams based on their count.
7.Getting the sentences using tokenization and create the Array to append the sentence.
8.Iterate the sentences,trigrams,top 10 trigrams compare the each with the top 10 trigrams.
9.Print the concatenated array.

CODE:



OUTPUT:



Task-8
Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model  using  RMSE  and  R2  and  also  report  if  you  saw  any  improvement before and after the EDA.

Approach:
1.Import all the required packages from libraries
2.Read the dataset from the csv file
3.Before applying the EDA store the quality set in one variable and drop the quality variable and store the data in the another variable.
4.perform linear regression and store the output.
5.Evaluate the performance
6.After applying EDA train the data sets.
7.Count the null values.Handling the missing value.Eliminate the least values from the sets.
8.After perform the linear regression and store the output.
9.Evaluate the performance

CODE:







OUTPUT:







 








