We have two main datasets we use for this course

1. Covid data from Microsoft AKA Bing Covid Data. The dataset is too large for Github since it only allows 25mb. Therefore, it was moved to Azure into a public datalake. Here is more documentation about the dataset

a. The assigned dataset is Bing Covid19 dataset: https://github.com/microsoft/Bing-COVID-19-Data (You can use the class dataset on our servers)

b. You cannot download this dataset from GitHub anymore. You will need download it from Azure. Which is here: [Bing COVID-19 - Azure Open Datasets | Microsoft Learn](https://learn.microsoft.com/en-us/azure/open-datasets/dataset-bing-covid-19?tabs=azure-storage).

c. We then need to scroll down to the .csv file located toward the bottom of the page: CSV: https://pandemicdatalake.blob.core.windows.net/public/curated/covid-19/bing_covid-19_data/latest/bing_covid-19_data.csv

d. When I downloaded the dataset it was: 560 mb

2. Our second dataset is one I chose. You will use this secondary dataset only for your homework. For you final, you will need to pick a secondary dataset to work with. Here is the unemployment dataset

a. I used a dataset for Unemployment (professor’s example) https://oui.doleta.gov/unemploy/claims.asp then joined the dataset on State and Unemployment File Date. You should do something similar.

b. To upload the data to SQL Server I used the method we will demonstrate in class. I like to use the SQL Server interface on my local instance. Then backup the database as a ‘Export Data-tier Application’. This will create a .bacpac. Then all we do is ‘Import Data-tier Application’ . These settings are under Task. 


![image](https://github.com/timothyjpauley/BIDD330_Spring2024/assets/23246939/ba1253c7-f4b8-4a39-beba-902818066ded)
