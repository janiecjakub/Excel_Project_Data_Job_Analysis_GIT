# Data Science Job Market Analysis – Excel Project

## Excel Skills Used

The following Excel tools and features were used throughout the analysis:

- **PivotTables**
- **PivotCharts**
- **DAX (Data Analysis Expressions)**
- **Power Query**
- **Power Pivot**


## Data Jobs Dataset

The dashboard is based on an Excel dataset containing job postings from 2023 to 2026. The dataset includes detailed information about each job listing, such as:

- Job Details: Job titles, job categories, and company names.

- Location: Job locations, countries, and search locations.

- Salary Information: Salary rates, average annual salaries, and average hourly salaries.

- Employment Details: Employment types, work schedules, and remote work availability.

- Job Requirements: Required skills, skill categories, and whether a degree is required.

- Additional Information: Job posting dates, health insurance availability, and job posting sources.

This dataset provides a foundation for exploring salary trends, comparing job opportunities, and identifying the most in-demand skills across the data job market.  

---

## Do More Skills Lead to Higher Salaries?

### Skill: Power Query (ETL)

#### Extract

I started by using Power Query to import the original dataset and create two separate queries:

- 🗃️ The first query contained information about all data-related job postings.
- 🔧 The second query contained the skills associated with each job ID.

#### Transform

Next, I transformed both queries by changing column data types, removing unnecessary columns, cleaning text values, and trimming excess whitespace.

- 📊 `data_jobs_all`

  <!--[Screenshot 1]()-->

- 🛠️ `data_job_skills`

  <!--[Screenshot 1]()-->

#### Load

Finally, I loaded both transformed queries into the Excel workbook, preparing the data for further analysis.

-  `data_jobs_all`

  <!--[Screenshot 1]()-->

- `data_job_skills`

  <!--[Screenshot 1]()-->

### Analysis

#### Insights

- The analysis shows a positive relationship between the number of skills required in job postings and median salaries, particularly for positions such as Senior Data Engineer and Data Scientist.
- Roles requiring fewer skills, such as Business Analyst, generally offer lower median salaries. This suggests that more specialized skill sets may be associated with higher earning potential.

<!--[Screenshot 1]()-->


These findings highlight the importance of developing a diverse and relevant skill set. Acquiring additional technical skills can improve career opportunities and potentially increase earning potential, especially when targeting more specialized data roles.

---

## How Do Data Job Salaries Compare Between Poland and Other Countries?

### Skills: PivotTables & DAX

#### PivotTable

- I created a PivotTable using the Data Model built with Power Pivot.
- I added `job_title_short` to the Rows area and `salary_year_avg` to the Values area.
- I then created a measure to calculate the median annual salary specifically for jobs in Poland.

```dax
=CALCULATE(
    MEDIAN(data_jobs_all[salary_year_avg]),
    data_jobs_all[job_country] = "Poland"
)
```

#### DAX

To calculate the overall median annual salary, I used the following DAX measure:

```dax
Median Salary := MEDIAN(data_jobs_all[salary_year_avg])
```

### Analysis

#### Insights

- Positions such as Senior Data Engineer and Data Scientist offer some of the highest median salaries in both Poland and other countries, highlighting the strong demand for advanced data-related expertise.
- The comparison between Poland and other countries reveals differences in salary levels across various data-related roles. These differences may be influenced by local economic conditions, demand for technical skills, and the development of the technology sector.
- Comparing salaries across these regions provides a better understanding of how the Polish data job market differs from the international market.

<!--[Screenshot 1]()-->


Understanding salary differences between Poland and other countries can help data professionals evaluate their career opportunities, make more informed career decisions, and prepare for salary negotiations. It also provides companies with useful insights when setting competitive compensation levels.

---

## What Are the Most In-Demand Skills Among Data Professionals?

### Skill: Power Pivot

#### Power Pivot

- I created a Data Model by integrating the `data_jobs_all` and `data_job_skills` tables.
- Since the data had already been cleaned using Power Query, I used Power Pivot to establish relationships between the two tables.

#### Data Model

I created a relationship between the two tables using the `job_id` column.

<!--[Screenshot 1]()-->

#### Power Pivot Menu

I used the Power Pivot menu to manage the Data Model and create measures, making the analysis more efficient.

<!--[Screenshot 1]()-->

### Analysis

#### Insights

- SQL and Python are among the most frequently requested skills in data-related job postings, highlighting their importance in data processing, analysis, and automation.
- Cloud technologies such as AWS and Azure are also highly востребованы in the data job market, reflecting the growing importance of cloud computing and big data solutions.
- The results show that both fundamental programming skills and knowledge of modern cloud technologies are valuable for data professionals.

<!--[Screenshot 1]()-->

Understanding which skills are most frequently requested by employers helps data professionals identify areas for improvement and prioritize their learning. It also highlights the technologies that are worth focusing on when preparing for a career in data.

---

## How Much Do the Top 10 Skills Pay?

### Skill: Advanced Charts (PivotChart)

#### PivotChart

I created a combination PivotChart to visualize median salaries alongside the likelihood of a skill appearing in job postings.

- **Primary Axis:** Median Salary (Clustered Column)
- **Secondary Axis:** Skill Likelihood (%) (Line with Markers)

To improve the chart's readability, I added chart and axis titles, removed unnecessary gridlines, and changed the line markers to diamond shapes.

### Analysis

#### Insights

- Skills such as Python, Oracle, and SQL are associated with higher median salaries, suggesting their importance in well-paid data-related positions.
- Skills such as PowerPoint and Word show lower median salaries and skill likelihood, indicating that they are less specialized in the context of high-paying technical roles.
- The comparison between salary levels and skill demand helps identify which technical skills offer the strongest combination of market demand and earning potential.

<!--[Screenshot 1]()-->

This analysis highlights the importance of investing time in developing valuable technical skills such as Python and SQL. These skills are frequently associated with higher-paying data roles and can help professionals improve their position in the competitive technology job market.

---

## Conclusion

As a data former job seeker, I decided to explore the data science job market through this Excel-based project. Using a dataset containing real-world job postings from 2023, I analyzed job titles, salaries, locations, and required skills to uncover valuable insights into the industry.

By leveraging Excel tools such as Power Query, PivotTables, DAX, Power Pivot, and PivotCharts, I explored the relationship between the number of required skills and salary levels, compared compensation in Poland with other countries, and identified the most in-demand and highest-paying skills.

The analysis highlighted the importance of technical skills such as Python and SQL, as well as the growing relevance of cloud technologies like AWS and Azure. It also demonstrated how salary expectations can vary depending on job roles and geographical location.

I hope this project provides useful insights into the data job market and serves as a practical reference for anyone looking to develop their skills and pursue a career in data analytics or data science.
