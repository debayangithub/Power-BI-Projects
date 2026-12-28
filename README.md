# Data Professional Survey Breakdown | Power BI

## Project Overview

This project analyses responses from a **Data Professional Survey** and presents the findings in an interactive Power BI dashboard. The report explores the backgrounds, roles, preferences, compensation and job satisfaction of people working in or pursuing data-related careers.

The dashboard is designed to turn survey responses into an accessible visual summary, helping viewers explore the data professional landscape and compare key trends across job roles, programming-language preferences, countries and workplace satisfaction.

## Main Dashboard

> **Add your main dashboard screenshot here.**  
> Save the screenshot in the repository's `images` folder using the filename `Main Dashboard.png`.

<img width="1322" height="745" alt="image" src="https://github.com/user-attachments/assets/8181aeb6-2753-498d-b894-e6b7c17ba1c3" />

*Figure 1: Main Power BI dashboard.*

## Dataset

- **Source file:** `Power BI - Final Project.xlsx`
- **Worksheet:** `Data Professional Survey`
- **Records:** 630 survey responses
- **Columns:** 28
- **Subject:** Demographics, career roles, salary bands, industries, programming-language preferences, job-search priorities and job satisfaction.

The source workbook also contains respondent-level fields such as a unique ID and email field. Review and remove or anonymise any personally identifying information before publishing the dataset in a public GitHub repository.

## Dashboard Contents

The report contains one dashboard page titled **Data Professional Survey Breakdown**. The visuals cover the following areas:

| Visual | What it communicates |
|---|---|
| Count of Surveys | Number of survey responses represented in the report. |
| Average Age | Average age of respondents. |
| Average Salary by Job Role | Compares the average salary measure across job roles. |
| Favourite Programming Language by Job Role | Shows programming-language preferences across respondent job roles. |
| Respondents by Country | Shows the geographical distribution of survey participants. |
| Salary Satisfaction Gauge | Displays the average respondent rating for satisfaction with salary. |
| Work/Life Balance Satisfaction Gauge | Displays the average respondent rating for work/life balance. |
| Difficulty Breaking into Data | Shows how respondents describe the difficulty of entering the data field. |

## Key Questions Explored

1. How many people participated in the survey?
2. What is the average age of the respondents?
3. Which job roles are represented in the survey?
4. How does the average salary measure compare across job roles?
5. Which programming languages are most preferred, and how do preferences vary by role?
6. Which countries are represented in the survey?
7. How satisfied are respondents with their salary and work/life balance?
8. How difficult did respondents find it to break into the data profession?

## Tools and Technologies

- **Microsoft Power BI Desktop** — report development and data visualisation.
- **Microsoft Excel** — source dataset.
- **Power Query** — data import and preparation within Power BI, where applied.
- **DAX** — measures and aggregations used in the report, where applied.

## Project Workflow

1. **Understand the dataset**  
   Reviewed the survey workbook, its worksheet structure, columns and response fields.

2. **Load the data**  
   Imported the `Data Professional Survey` worksheet from the Excel workbook into Power BI Desktop.

3. **Prepare the data**  
   Reviewed data types and fields for use in the report. Document any specific cleaning or transformation steps you performed here.

4. **Build the visuals**  
   Created KPI cards, comparison charts, a country-distribution visual and satisfaction/difficulty visuals to answer the project questions.

5. **Arrange the dashboard**  
   Organised the visuals on a single report page under the title *Data Professional Survey Breakdown*.

6. **Review the report**  
   Checked that the visuals communicate the survey findings clearly and that the report opens correctly in Power BI Desktop.

## Repository Structure

Use the following structure when uploading the project to GitHub:

```text
Data-Professional-Survey-Breakdown/
│
├── Data Professional Survey Breakdown.pbix
├── Power BI - Final Project.xlsx
├── README.md
└── Final Dashboard.png
```

## How to View the Project

1. Download or clone this repository.
2. Install **Microsoft Power BI Desktop**.
3. Open `Data Professional Survey Breakdown.pbix`.
4. If Power BI prompts you to locate the source workbook, select `Power BI - Final Project.xlsx` from the project folder and update the source path if required.
5. Refresh the data if prompted.
6. Open the report page named **Data Professional Survey Breakdown** and interact with the visuals.

## How to Add the Dashboard Screenshot

1. Open the `.pbix` file in Power BI Desktop.
2. Go to the report page **Data Professional Survey Breakdown**.
3. Maximise the Power BI window and adjust the page view so the complete dashboard is visible.
4. Capture a screenshot using `Win + Shift + S` on Windows.
5. Save the image as **Main Dashboard.png**.
6. In the GitHub project, create a folder named `images` if it does not already exist.
7. Upload `Main Dashboard.png` into the `images` folder.
8. Keep the image filename and folder name exactly as shown in the README image link. GitHub is case-sensitive.
9. Open the repository's `README.md` and check that the screenshot appears below the **Main Dashboard** heading.

## Learning Outcomes

This project demonstrates practical experience in:

- Working with a survey dataset containing multiple categorical and numerical fields.
- Building a one-page Power BI report.
- Presenting KPIs and comparisons through different visual types.
- Exploring career, salary, location and job-satisfaction patterns.
- Communicating survey findings through a dashboard.

## Project Files

- **Power BI report:** `Data Professional Survey Breakdown.pbix`
- **Excel dataset:** `Power BI - Final Project.xlsx`
- **Dashboard screenshot:** `images/Main Dashboard.png`

---

*Created as a Power BI data-visualisation portfolio project.*
