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

