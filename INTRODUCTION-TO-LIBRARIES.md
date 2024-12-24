# WHAT IS A LIBRARY
* A machine learning library is a compilation of function and routines readily available for use.
* Helps write complex programs while not writing a lot of code.
* Library are integral to ML and a HUGE reason why we use python in machine learning
* Libraries: PANDAS, NumPy, Matplotlib

## Introduction of pandas
* Pandas is a python library for data manipulation. It offers data  structures like DataFrames and series, enabling to  work with data structure seamlessly. You can think of a DataFrame as  a table  where data is organized  into row and column.

>Importing Pandas  

First thing to do when using any library is to import the library.

`import pandas as pd`

>Reading a CSV File

* Lets begin by reading a csv file. A csv file is a file that begins  with comma  seperated values. There are a few ways you can upload a csv file into a collab notebook.
1. Click on the folder icon on the left hand side of the notebook. Click on the upload file button on the top left corner. upload the desired csv file.

`dataset=pd.read_csv(/filename.csv)`

2. use drive to upload the csv file using the code below. 

`from google.collab import drive`

`drive.mount('/content/drive')`

`dataset = pd.read_csv('/content/drive/MyDrive/filename.csv')`

3. You can upload a csv file from URL which will  we what we do for this  example Pandas lesson