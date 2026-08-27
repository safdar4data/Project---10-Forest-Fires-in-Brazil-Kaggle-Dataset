🔥 Amazon Forest Fire Data Analysis

A practical Data Analytics project using Python, Pandas, Seaborn & Matplotlib

This project analyzes the Amazon Forest Fire dataset (amazon.csv) using Python.
It covers data loading, inspection, cleaning, missing-value checking, aggregation, and visualization of fire reports by month, year, state, and day of the week.

👨‍🏫 Trainer & Author

Md Safdar
Senior Trainer for Data Analytics
Intensive Institute, New Delhi

📞 Phone: 9810845947
📧 Email: safdar.ncpul@gmail.com
🔗 LinkedIn: Md Safdar

📌 Project Overview

The objective of this project is to explore and analyze reported fire data from the Amazon region and answer practical data-analysis questions using Python.

Key Technologies

🐍 Python

🐼 Pandas

📊 Matplotlib

🎨 Seaborn

📓 Jupyter Notebook

📄 CSV Dataset

🗂️ Project Structure

Amazon-Fire-Data-Analysis/
│
├── 📓 Amazon_Fire_Data_Analysis.ipynb
├── 📄 amazon.csv
└── 📖 README.md

🚀 Libraries Used

import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

📥 Load the Dataset

The notebook loads the dataset using:

data = pd.read_csv("amazon.csv", encoding="iso-8859-1")

🔎 Data Analysis Tasks

1️⃣ Display Top 5 Rows

data.head()

Displays the first five rows of the dataset.

2️⃣ Display Last 5 Rows

data.tail()

Displays the last five rows of the dataset.

3️⃣ Find Dataset Shape

data.shape

print("Number of rows", data.shape[0])
print("Number of columns", data.shape[1])

Finds the total number of rows and columns.

4️⃣ Get Dataset Information

data.info()

Displays information about:

Number of rows

Number of columns

Column names

Data types

Memory usage

5️⃣ Check and Remove Duplicate Data

dup_data = data.duplicated().any()
print("Is there any duplicate data?", dup_data)

data = data.drop_duplicates()

Checks whether duplicate records exist and removes them.

6️⃣ Check Null Values

data.isnull().sum()

Finds the number of missing values in each column.

7️⃣ Get Overall Statistics

data.describe()

For a broader statistical summary:

data.describe(include='all')

8️⃣ Rename Months to English

The original month names are converted into English/English-style abbreviated names:

data['month_new'] = data['month'].map({
    'Janeiro': 'jan',
    'Fevereiro': 'feb',
    'Marco': 'march',
    'Abril': 'april',
    'Maio': 'may',
    'Junho': 'june',
    'Agosto': 'august',
    'Septembro': 'sep',
    'Outubro': 'oct',
    'Novembro': 'nov',
    'Dezembro': 'dec'
})

This creates a new column named month_new.

📊 Analysis & Visualization

9️⃣ Total Number of Fires Registered

The dataset shape is inspected as part of the analysis:

data.shape

🔟 Month with Maximum Number of Fires

data1 = data.groupby('month_new')['number'].sum()
data1

This groups the records by month and calculates the total number of fires reported in each month.

Visualization

plt.figure(figsize=(10, 6))

sns.barplot(
    x="month_new",
    y="number",
    data=data1_df
)

plt.title("Month vs Number")
plt.xlabel("Month")
plt.ylabel("Number")
plt.show()

1️⃣1️⃣ Year with Maximum Number of Fires

data2 = data.groupby('year')['number'].sum()
data2

This calculates the total number of fires reported for each year.

Visualization

plt.figure(figsize=(10, 6))

sns.barplot(
    x="year",
    y="number",
    data=data2_df
)

plt.title("Year vs Number")
plt.xlabel("Year")
plt.ylabel("Number")
plt.show()

1️⃣2️⃣ State with Maximum Number of Fires

data3 = data.groupby('state')['number'].sum().reset_index()
data3

This calculates the total number of reported fires for each state.

Visualization

plt.figure(figsize=(10, 6))

sns.barplot(
    x="state",
    y="number",
    data=data3
)

plt.xticks(rotation=75)
plt.title("State vs Number")
plt.xlabel("State")
plt.ylabel("Number")

1️⃣3️⃣ Total Number of Fires Reported in Amazonas

data[data['state'] == "Amazonas"]['number'].sum()

This finds the total number of fires reported in Amazonas.

1️⃣4️⃣ Fires Reported in Amazonas — Year Wise

data4 = data[
    data['state'] == "Amazonas"
].groupby('year')['number'].sum().reset_index()

data4

Visualization

plt.figure(figsize=(10, 6))

sns.barplot(
    x="year",
    y="number",
    data=data4
)

plt.xticks(rotation=75)
plt.title("Year vs Number")
plt.xlabel("Year")
plt.ylabel("Number")

1️⃣5️⃣ Fires Reported in Amazonas — Day Wise

First, select Amazonas records and convert the date column:

data6 = data[data['state'] == "Amazonas"].copy()

data6['date'] = pd.to_datetime(data6['date'])

Group the fires by day of the week:

import calendar

day = data6.groupby(
    data6['date'].dt.dayofweek
)['number'].sum()

day.index = [
    calendar.day_name[x]
    for x in range(7)
]

day

Visualization

sns.barplot(
    x=day.index,
    y=day.values
)

plt.title("Fires in Amazonas by Day of the Week")
plt.xlabel("Day")
plt.ylabel("Number of Fires")
plt.xticks(rotation=45)
plt.show()

1️⃣6️⃣ Fires Reported in 2015 — Month Wise

fire = data[
    data['year'] == 2015
].groupby('month_new')['number'].sum().reset_index()

fire

Visualization

plt.figure(figsize=(10, 6))

sns.barplot(
    x="month_new",
    y="number",
    data=fire
)

plt.show()

This visualizes the number of fires reported in each month of 2015.

1️⃣7️⃣ Average Number of Fires — State Wise

data8 = data.groupby('state')['number'].mean().sort_values(
    ascending=False
).reset_index()

data8

This calculates the average number of fires reported for each state and sorts the states from highest to lowest average.

Visualization

plt.figure(figsize=(10, 6))

sns.barplot(
    x="state",
    y="number",
    data=data8
)

plt.xticks(rotation=75)
plt.show()

1️⃣8️⃣ State Names Where Fires Were Reported in December

data[data['month_new'] == "dec"]['state']

This displays the state names associated with fire reports recorded in December.

🧠 Skills Demonstrated

This project demonstrates practical skills in:

✅ Reading CSV files with Pandas

✅ DataFrame inspection

✅ Checking data types

✅ Finding dataset shape

✅ Detecting duplicate records

✅ Removing duplicates

✅ Checking missing/null values

✅ Descriptive statistics

✅ Data transformation

✅ GroupBy operations

✅ Aggregation using sum() and mean()

✅ Date and time conversion

✅ Extracting day of week from dates

✅ Filtering data

✅ Sorting data

✅ Creating bar charts

✅ Data visualization with Seaborn

✅ Chart customization with Matplotlib

📈 Key Pandas Techniques

Some important techniques used in this project:

data.head()
data.tail()
data.shape
data.info()
data.describe()
data.duplicated()
data.drop_duplicates()
data.isnull().sum()
data.groupby()
data.sum()
data.mean()
data.sort_values()
data.reset_index()
data.to_datetime()

🎯 Learning Outcomes

After completing this project, learners can understand how to:

Load a real-world CSV dataset.

Inspect and understand a DataFrame.

Clean duplicate records.

Identify missing values.

Perform filtering and grouping.

Calculate totals and averages.

Work with date-based data.

Analyze data by month, year, state, and weekday.

Create meaningful visualizations.

Present analytical findings in a clear format.

👨‍💻 About the Trainer

Md Safdar

Senior Trainer for Data Analytics
Intensive Institute, New Delhi

I work in Data Analytics training, helping learners develop practical skills in Python, Pandas, data visualization, and analytical problem-solving through hands-on projects.

Connect With Me

📞 Phone: 9810845947

📧 Email: safdar.ncpul@gmail.com

🔗 LinkedIn: www.linkedin.com/in/md-safdar-595449

⭐ GitHub Project

If you find this project useful for learning Data Analytics, feel free to ⭐ Star the repository and use the notebook for practice.

📜 License

This project is intended for educational and learning purposes.

<div align="center">

🔥 Amazon Fire Data Analysis

Learn • Analyze • Visualize • Grow

Md Safdar | Senior Trainer for Data Analytics | Intensive Institute, New Delhi

</div>
