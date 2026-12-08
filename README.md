# ETL_Analysis_and_Visualization

![Monthly Retail Trade](mrts.jpg)

>## Table of Contents Example
* [About the Project](#about_the_project)
* [How to Run](#how_to_run)
* [Tools](#tools)
* [References](#references)

<a class="anchor" id="about_the_project"></a>
>## About the Project

This project uses an Extract, Transform, and Load (ETL) process to prepare monthly U.S. retail sales data from January 1992 through February 2021. I combined 30 Excel worksheets into a single CSV with 22,750 records and five columns. I also wrote a script to load the data into MySQL and used SQL queries to check the loaded records.

I used Python to explore long-term sales trends, year-over-year changes, and 12-month rolling averages. Among the stores I compared, sporting goods stores grew the most from 1992 to 2020, while bookstore sales declined. The analysis also shows seasonal sales patterns and a sharp drop in clothing store sales in 2020.

<a class="anchor" id="how_to_run"></a>
>## How to Run

Open the analysis notebook on GitHub to view the saved charts. To reproduce them locally, keep the notebook and `mrtssales_clean.csv` in the same folder, install pandas and Matplotlib in your Jupyter environment, and select **Run All**.

The charts use the included CSV. To try the optional SQL queries, load the data with the ETL notebook and set `run_mysql = True` in the analysis notebook.


<a class="anchor" id="tools"></a>
>## Tools

1. Jupyter Notebook
2. Python
3. Pandas
4. Matplotlib
5. MySQL
6. mysql.connector
7. getpass
8. pathlib
9. csv

<a class="anchor" id="references"></a>
>## References

[U.S. Census Bureau - Monthly Retail Trade Survey](https://www.census.gov/retail/mrts/about_the_surveys.html) - census

[Pandas documentation - DataFrame.pct_change](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.pct_change.html) - Pandas Documentation

[Pandas documenatation - Windowing operations](https://pandas.pydata.org/docs/user_guide/window.html) - Pandas Documentation# ETL_Analysis_and_Visualization
