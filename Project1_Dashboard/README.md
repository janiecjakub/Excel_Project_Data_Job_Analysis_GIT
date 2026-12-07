# Salary Dashboard
![Salary & Skills Analysis](https://github.com/user-attachments/assets/6dafcc14-a44a-4aeb-9585-1755250dc3b7)

## Introduction

This data jobs salary dashboard was designed to provide insights into salaries across different data-related roles and countries, helping job seekers make more informed career decisions.  

## Dashboard File
[Checkout this project here!](Project1_Dashboard) 

## Excel Skills Used  
The following Excel skills and techniques were uesd to develop this project:

- **Formulas and functions**
- **Charts**
- **Data Validation**

## Data Jobs Dataset

The dashboard is based on an Excel dataset containing job postings from 2023 to 2026. The dataset includes detailed information about each job listing, such as:

- Job Details: Job titles, job categories, and company names.

- Location: Job locations, countries, and search locations.

- Salary Information: Salary rates, average annual salaries, and average hourly salaries.

- Employment Details: Employment types, work schedules, and remote work availability.

- Job Requirements: Required skills, skill categories, and whether a degree is required.

- Additional Information: Job posting dates, health insurance availability, and job posting sources.

This dataset provides a foundation for exploring salary trends, comparing job opportunities, and identifying the most in-demand skills across the data job market.  

## Dashboard Build

### Interactive filters

<img width="1611" height="122" alt="Screenshot 2026-12-02 224259" src="https://github.com/user-attachments/assets/031b717f-2788-4603-97d3-f513a8eed8c5" />  

The dashboard includes three dropdown lists that allow users to filter the data by job title, country, and employment type. Each filter is controlled by *data validation* rules, ensuring that users can only select valid options and preventing incorrect inputs.  

### KPI Cards

<img width="1611" height="159" alt="Screenshot 2026-12-02 224259 - Copy - Copy" src="https://github.com/user-attachments/assets/2e4edf0e-dfdd-487e-8ce6-b17fc483a207" />  


The dashboard features KPI cards that dynamically display key metrics based on the selected filters, allowing users to quickly monitor important figures such as median salary, the number of job postings, and the most popular platform for finding job opportunities in their desired roles.

### Charts

<img width="1611" height="323" alt="Screenshot 2026-12-02 224259 - Copy" src="https://github.com/user-attachments/assets/4bb3dd56-0a6a-4148-8db3-91f0b8a81ba8" />  

The dashboard uses Excel charts to compare median salaries across different job positions and countries. A horizontal bar chart makes salary differences easy to interpret, while a color-coded map visualizes salary levels across the global job market. These visualizations reveal salary trends, highlighting that senior and engineering roles generally offer higher compensation than analyst positions, as well as variations in salaries between countries.

## Formulas and Functions

### Median Salary by Job Titles

```excel
=MEDIAN(
    IF(
        (jobs[job_title_short]=A2)*
        (jobs[job_country]=country)*
        (ISNUMBER(SEARCH(type,jobs[job_schedule_type])))*
        (jobs[salary_year_avg]<>0),
        jobs[salary_year_avg]
    )
)
```

**Formula Explanation:**

- **Multi-Criteria Filtering:** Filters salary data based on job title, country, and schedule type while excluding records with zero salary values.
- **Array Calculation:** Combines the `MEDIAN()` and `IF()` functions to calculate the median salary from records that meet all specified conditions.
- **Dynamic Analysis:** Allows users to explore salary differences across job titles, countries, and employment types.
- **Formula Purpose:** Calculates the median annual salary based on the selected job title, country, and schedule type. The result is displayed in the dashboard table.

### Count of Job Schedule Types

```excel
=FILTER(J2#,(NOT(ISNUMBER(SEARCH("and",J2#))+ISNUMBER(SEARCH(",",J2#))))*(J2#<>0))
```

**Formula Explanation:**

- **Data Filtering:** Uses the `FILTER()` function to remove entries containing the words "and" or commas.
- **Excluding Invalid Values:** Removes zero values from the resulting list.
- **Dynamic Results:** Automatically updates the output when the source data changes.
- **Formula Purpose:** Generates a filtered list of job schedule types used as a source for the dashboard's selection options.
## Data Validation

### Filtered Lists

Data Validation was implemented for the **Job Title**, **Country**, and **Employment Type** selection fields using predefined lists.

This approach provides several benefits:

- **Consistent Input:** Restricts user selections to predefined values.
- **Error Prevention:** Prevents invalid or inconsistent entries.
- **Improved Usability:** Simplifies dashboard navigation and ensures that filters return accurate results.

## Conclusion

This project allowed me to explore salary trends across various data-related job titles using Excel. Based on a dataset from my Excel course, I developed an interactive dashboard that enables users to compare median salaries by job title, country, and employment type.

By combining Excel formulas, dynamic arrays, and Data Validation, I created a tool that provides insights into salary differences across geographical markets and employment arrangements. The analysis can help job seekers better understand salary trends and make more informed career decisions.
