This is a placeholder for the introduction to Tableau

we would upload it here

Module 03 Assignment

Assignment 03 requires you to install python, pip, & Jupyter Notebook. The first assignment in Jupyter Notebook is more about setting things up than creating visualizations. Operationally, we need to keep python, pip updated and install several packages on our machine. Additionally, we need to connect to our SQL Server Instance. Again, I always like to repeat this. This is a SQL Server Database certificate. Therefore, we always build for future scaling. Do not upload csv files. Always use a data warehouse for the backend.
![image](https://github.com/timothyjpauley/BIDD330_Spring2024/assets/23246939/0e30196b-9e91-4df0-ba02-a8edae1470e7)

Besides the Jupyter Notebook you need to insert the Bing Covid database into your local instance using the documentation from the final. Then create a backup file as a data Extract data tier application. Next write a store procedure to change the datatypes to a more appropriate type.

Last of all, do a couple page write up on the following questions:
•	What did you learn about python & Jupyter Notebook?
•	What did you learn about inserting .csv files into SQL Server? How can we apply this to the final?
•	If you chose Jupyter Notebook as the final, how would you build it?
•	Would you recommend students attempt to build a demo of Databricks or do you think this is above the scope of this certificate?

REQUIREMENTS:
	Jupyter Notebook file completed. 40 POINTS
	C:\Python or where your python.exe was placed
	File Name should be: HW3_TimPauley.ipynp
	Follow the instructions in the homework. Overall, I am looking for you to demonstrate you can query a database in Jupyter Notebook. Your own, not mine.
	In a folder entitled: Jupyter_Notebook
	Your Database .bacpac file which should have your Team Color and Name : 35 POINTS
	C:\Backup
	In class we will complete the demo: InClassDemo_HowToInsertDataIntoSQLServer. If you do not complete it in class, this is homework
	File Name should be: Black_Tim.bacpac
	In a folder: Backup
•	Write Up: 25 POINTS
	Summary of what you learned
	2 helpful screenshots
	2 pages
	At your GutHub account optionally word.doc

![image](https://github.com/timothyjpauley/BIDD330_Spring2024/assets/23246939/7d200644-40e7-4c41-acac-c074006e2902)

REVIEW THE FOLLOWING ARTICLES/VIDEOS:
•	Scan https://en.wikipedia.org/wiki/Project_Jupyter
•	Also review https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/What%20is%20the%20Jupyter%20Notebook.html
•	Why Jupyter is data scientists’ computational notebook of choice: https://www.nature.com/articles/d41586-018-07196-1
o	Review this example from the article in this GitHub repo: https://github.com/jperkel/example_notebook

ALSO SCAN THE FOLLOWING HELPFUL RESOURCES:
•	https://towardsdatascience.com/do-you-know-python-has-a-built-in-database-d553989c87bd
•	https://www.dataquest.io/blog/python-pandas-databases/
•	https://datatofish.com/pandas-dataframe-to-sql/

CREATE A JUPYTER NOTEBOOK DOCUMENT:

Step 1: Open Command Prompt

Step 2: Install packages

pip install pydbc

pip install pandas

pip install sqlalchemy

pip install matplotlib

pip install update

pip install warnings

pip install notebook

Step 3: Run Jupyter Notebook

jupyter notebook

Step 4 Create new file for your homework. This should be something like HW3_TimPauley

Note: I saved my file in Desktop. 
 

In this assignment you will be running code from the database you built. My database is Black_Tim. Yet your database will be your team name and your name.

Step 5 Run a query for Fact Unemployment. Perhaps do a TOP 10

import pyodbc 
conn = pyodbc.connect('DRIVER={SQL Server};SERVER=uwc-studentsql.continuum.uw.edu\\uwcbiddsql;DATABASE=Black_Tim;UID=tpauley;PWD=angryB3an39')
###conn = pyodbc.connect('DRIVER={ODBC Driver 18 for SQL Server};SERVER=test;DATABASE=test;UID=user;PWD=password')

cursor = conn.cursor()
cursor.execute("SELECT TOP 10 * FROM [dbo].[FactUnemployment]")
for i in cursor:
    print(i)



 


•	Step 6: Do a Jupyter Magic command. You could barrow one of mine. Yet the point is to type it in

 
import warnings
warnings.filterwarnings("ignore", category=DeprecationWarning)

•	Step 6: Connect to SQL
# Connect to SQL


•	Step 7: Query the Fact Covid table

cursor = conn.cursor()
cursor.execute('SELECT * FROM [dbo].[FactCovid]')

for i in cursor:
    print(i)


 

Pandas
Lets kill those annoying warnings

 

import pyodbc 
import pandas as pd
from sqlalchemy import create_engine
import matplotlib.pyplot as plt
import warnings
warnings.filterwarnings("ignore", category=DeprecationWarning)


Step 8: Set a pandas data frame to unemployment table

dataframeUnemployment = pd.read_sql("SELECT U.[State], SUM(U.[Initial Claims]) [ClaimsYTD] FROM [dbo].[FactUnemployment] U GROUP BY U.[State];", conn)
print(dataframeUnemployment)


 



•	Step 9: Query the bing covid table "select * from [dbo].[FactTable_Bing_2022]”

Your code should go here in the Jupyter Notebook

•	Step 10: Write an interesting query using the FactTable bing



SUBMIT YOUR DOCUMENT TO CANVAS:

Use the process of zipping your folder and submitting to the assignment 3 link. The homework folder should be: BIDD330_HW3_TimPauley.With subfolders for each part of the assignment

•	Ideally, I would like you to copy / paste this in GutHub. Yet, if you have a problem publishing it, please keep it here

 
