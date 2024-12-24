> # PYTHON FUNDAMENTALS
>> ## VARIABLES & PRINTING
>>> ### print Statement
Printing: Prints what the variable or text in the parentheses to the console.

`print("Hello World!!")` //Prints Hello World to console

* Keyword: print 
* parentheses: ()
* Quotation marks: ""

Notice how Hello World!! is in quotation marks. This is because Hello World!! is  a string value. Without the quotation marks python will interpret the words as variables.

>>>### Main Data Types

* Boolean : True/False
* Integer: Negative and positive whole number
* Float: decimal number
* String: A sequence of character surrounded with quotation marks

`msg = "Hello World!!"`

`print(msg)`

`hasCat=True`

`print("I have a cat:"+str(hasCat)) #<-- This is a string concatination, I am adding a String to a variable`

`age =  6`

`print("I am "+str(age)+" years old")`

`balance = 25000.25`

`print("You have"+str(balance)+"balance left in your bank account")`

>> ## CONDITIONALS
* == --> To compare two values you must use ==.
Example: `x= "Dog"` and `y="cat"` and `z="Dog"` `print(x==y)` `print(x==z)` Output: `False` and `True`
* != --> To check if two variables are not equal to each other must use !=.
Example: `x= "Dog"` and `y="cat"` and `z="Dog"` `print(x!=y)` `print(x!=z)` Output: `True` and `False`
* (<=) --> To check if one value is less than  and equal to other.
* (>=) --> To check if one value is grater than and equal to other.
* (<) --> To check if one value is less than to other.
* (>) --> To check if one value is grater than to other.

>> ## LOGICAL  OPERATORS
* `and` --> Check if both are True
x= True
y= False
z= True
print(x and y)
print (x and z)
Output: 
`False`
`True`
* `or`  --> Check if one or other is True
x= True
y= False
z= False
print(x or y)
print (y or z)
Output:
`True`
`False`
* `not` --> Check if the opposite is True
x= True
y= False
print(not x)
print (not y)
Output:
`False`
`True`

>> ## LOOPS
*  Create a variable (in this case i) and give it a range (start value, end value+1, add_value for each time)
*  It will keep looping again and again adding the add_value each time 
*  everything that is intended is in the loop
`for i in range(0,51,1): print(2**i)`

* You can also just print out i (notice the how the add_value defaults to 1 and the start_value defaults to 0
`for i in range(10):`
 `print(i)`

* While loop
`myAge =  0`

`while 0<=myAge<=5:`

  `print("I am "+str(myAge)+" years old")`

  `myAge+=1`

* But while loop are not always fun. While loop can easily go on forever. That is why it is every important that the condition keeps changing and will **STOP** at some point of time. 
* In the example above the moment age exceed 5 the while loop would stop. if i did not increment my age by 1 each time it would have gone forever.

>> ## FUNCTIONS

* Functions are a way to organize and reuse code. For example if i wanted to add the first n numbers for any number n, I could use a function to reuse the code. Here is the Syntax:

* The numbers in the paranthesis is a parameter which you will call

`def addFirstNNums(n):`

 `sum = 0`

 `for i in range(n+1):`

  `sum = sum + i # you can write this as sum+=n as well`

 `return sum # give the value back out of the function`

`#functions dont run unless they are called `

`print(addFirstNNums(10))`

`print(addFirstNNums(5))`

>> ## LIST
* List are used to store data. for wxample if you want to store the ages of 10 people you could use a list to store it.

`# Storing the ages of people `
`ages  = [10,15,20,25,30,35,40,45,50,55]`

* You can also index into an array to gets specific numbers. Indexes stars from 0. for example, in the list above the index of 0 is 10, index of 1 is 15, index of two is 20,....,index of nine is 55

`print(ages[0]) # Return the value from index 0`

`print(ages[9]) # Return the value from index 9`

* These are the most important list function

`nums = [1,2,3,4,5]`

`nums.append(6) # add 6 to the end of the list`

`print("append() add 6 to the end ", nums)`

`nums.insert(2,9) # Add 9 to the index of 2`

`print("insert() add 9 to the index of 2",nums)`

`nums.remove(3) #Remove first occurance of 3 from the list`

`print("remove() removes 3",nums)`

`removed =nums.pop(0) # Removed items at index of 3 and return the value popped `

`print("pop() removes index 0", nums,"removed val:",removed)`

`numOfVal = nums.count(3) # Returns number of time 3 occurs in the list`

`print("count() count of 3", numOfVal)`

`lenOfList = len(nums) # Returns the length of the list`

`print("len() length of the list", lenOfList)`

* The function were append(), insert(),remove(),pop(),count(),len() if you ever need more function search up the functionality you want on google

>> ## SORTING 
* Another important algorithm that we can learn about is sorting.
* Say we have a list:[1,5,2,4,5,7], How do we sort this list to  [1,2,4,5,5,7]?
* Here is the pseudo code (or the algorithm written in plain english) for selection sort:

For an array of N elements 

* Go through 0->n-1 elements and find smallest, move smallest value to 0th index.
* Go through remaining elements 1->n-1  and find smallest, move smallest value to 1st index.
* ...................
* Go through remaining elements n-2 -> n-1 and find smallest, move smallest value to n-1th index.
>> ## DICTIONARIES

Dictionaries are also an another way to store an information. A dictionary in python is very similar to a dictionary in real life.
In real dictionary you can look up for a word to find a  meaning but in a python dictionary you look up a key to find the value. For example for the ages example above we make the key the name of the person and the value the age. 
