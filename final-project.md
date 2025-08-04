# Final Project

## Introduction
Voter participation is essential for the success of any democratic system. Strong democracies can only exist if the level of voter participation is high. With the increase in racial diversity in the US, the role of race in the US democratic system is drawing more attention from our policymakers in recent times. While we are aware that there is disparity in the levels of voter participation among different races, the different causes are not so clearly identified. Analysis of relevant data is an important step towards finding answers to such questions.

## The Voter Files
In the past, the availability of data was a bottleneck to finding answers to such questions. In recent times the amount of data has grown exponentially. Application of big-data techniques has become very important in dealing with such volumes of data. 

In this project, you will work with national voter file for the US. The voter files contain records for every registered voter in the US. A voter file exists for each state. Each file contains geographic, demographic, and household information. It also contains the history of voting for each registered voter.

### Data Contents
There were 726 columns of data before mostly empty columns have been removed. The accompanying [dictionary file](https://storage.googleapis.com/pstat135-data/voterfile/Voter%20File%20Format%20Source%20File%20Layout%2006-16-2020.xlsx) is useful for understanding the information contained in the file.

### Handling Data
- Many columns have missing data that will need to be handled appropriately
- Teams may want to split up the task and assign column sets to team members
- Files contain county and district level information
- FIPS codes should be used to uniquely identify counties across states
- The [uscounties.csv](https://storage.googleapis.com/pstat135-data/voterfile/uscounties.csv) file in the public bucket contains FIPS county codes by state

## How to Access the Voter File Data

This section assumes you are using your `@ucsb.edu` with your Google Cloud Platform account. If you are using a personal `@gmail.com` address, [submit your request to access the BigQuery tables](https://forms.gle/5A5SCKmTy9VmaPSy5). 

The files have been preprocessed and loaded into BigQuery tables. Each state data is available as a separate table. For example, the table for Alaska, AK, can be found at this path:

```bash
pstat-135-235-spring-2025.voterfile.AK
```

To test, query this table from [BigQuery studio](https://console.cloud.google.com/bigquery) with the following SQL command:

```sql
SELECT count(*) FROM `pstat-135-235-spring-2025.voterfile.AK`
```

The description of the fields are available in the Excel file provided. The fields with with more than 95% missing values have been removed.

In the final project, you will be asked to use many of the tools learned in the class to interact with voter file.

## 1. Data in BigQuery

### 1.1. Connect BigQuery table in Databricks Catalog. 

Refer to Assignment 2 for tips. Provide a screenshot in your project submission.

### 1.2. Shell Script in Cloud Shell

Using an AI assistant of your choice, write a shell script to count how many rows are in each table. Use a bash array of state codes and programmatically query each table. 

```bash
states=(
    AK AL AR AZ CO CT DC DE GA HI
    IA ID IL IN KS KY LA MA MD ME 
    MI MN MO MS MT NC ND NE NH NJ 
    NM NV OH OK OR RI SC SD TN UT 
    VA VT WA WI WV WY
)
echo "### One state : ${states[1]}"
echo "### All states: ${states[@]}"
```

Run your shell script in Google Cloud Shell. Briefly explain your shell script and include the script in your project submission.  

### 1.3. Voter Turnout Query

Using BigQuery Studio, we will make SQL queries to identify the following information.

Voter turn out proportions in AK for general elections in years 2000 through 2018. We want to plot the result, so we want the years in a column rather than in column name. We might ask ChatGPT to write us an SQL query. The following was sufficient information about the data to write an accurate query:  

```
In table voterfile.AK, columns names such as General_2018 exist for every general election years from 2000 to 2018. Create a query to calculate voter turnout proportion for each year. Each row is an individual and the value Y indicate that individual voted. Format the final result to be two columns, year and turnout, sorted by year.
```

Write the resulting SQL query and screenshot of a visualization that shows the voter turnout over these years.

![BigQuery Turnout Visualization](images/bq_turnout_viz.png)

### 1.3. BigQuery Notebook

Using BigQuery Notebook, execute the following command:  

```python
import bigframes.pandas as bf
df = bf.read_gbq("pstat-135-235-spring-2025.voterfile.AK")
df.head(20)
```

Which compute resource is the notebook running on? Which region? What do you learn with the "Open Job" page?

You can also run queries in a notebook cell like this:
```
%%bigquery results
[... your SQL query ...]
```
In the next cell, `results` will contain the output of your query.

Run your turnout query in a notebook cell, display results, then plot using suggested line plot:

![BigQuery Notebook Visualization](images/bq_notebook_viz.png)

Compare approaches in 1.2 and 1.3. What pros and cons are there?



## 2. Duplicate Data into Databricks

### 2.1. Choose a state and export the data to your Databricks storage location:  

1. Create a managed volume in Databricks  
    ![Catalog Volume](images/create_volume.png)  
1. Note the Storage Location under Details  
    ![Storage Location](images/volume_storage_location.png)
1. Extract `<state>` table to storage location. Refer to documentation on [GCP documentation](https://cloud.google.com/bigquery/docs/exporting-data#export_table_data). Use Parquet format, set SNAPPY compression, and print header to true.
    ![Extract Table to File](images/table_extracted.png)

### 2.2. Create a Databricks table from exported files in storage location.  

1. Using $\,\vdots\,$ menu, create table:
   ![Reconstructed Table](images/db_table.png)
1. Use "Advanced attributes" to set file format and "Create table"
   ![Create Table](images/create_table.png)
1. Now you have created a Databricks native database table.
   ![Table Info](images/table_summary.png)
    
### 2.3. EDA and Visualization with Databricks

1. Use at least 5 different Pyspark Pandas APIs to perform various data exploration tasks. Explain the documentation specification.
1. Visualize voter turnout by age groups: 20s, 30s, ..., 80+. Each age groups is to be plotted as a line trace in a shared plot.
1. Create a choropleth visualization of voter turnout rate by county for a chosen year.
1. Create a choropleth visualization of party affiliation by county.


### 3.3. Supervised and Unsupervised Learning

In this section, your group will propose two research questions that can be answered with the voter file data.

Some example questions could be 
1. Is there disparity in voter turnout among households based on income level?
2. How does house ownership and/or housing cost impact voting turnout?
3. Do counties with higher home ownership have higher voter turnout?
4. Does location of voting stations have any impact on voter turnout?
5. Is there a disparity in the number of voting stations between affluent and less affluent areas?
6. Is there a connection between school district quality and voter turnout?
7. What are leading causes for disparity in turnout for voters of different ethnicity?
8. What are some of the disparities in interests/lifestyle that impact voter turnout?

Based on your research questions, design one or two supervised or unsupervised learning question. 

Discuss the relevance of your questions to data-driven campaigning and interpret the results. Hypothetically, what sort of decisions can be made based on your results? Justify your answer.


## Submission

Prepare a Jupyter notebook of your team's work. Embed screenshots into the Jupyter notebook.

When preparing your submission package, create a Databricks archive (DBC file) and an html export (to see the visualizations). Create a zip file and submit to Canvas

One submission is sufficient for your group.