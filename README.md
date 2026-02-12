# Analysis of Higher Education Statistics in Uzbekistan

##  Project Overview
This project provides a comprehensive data-driven analysis of the higher education landscape in Uzbekistan. By leveraging national datasets from **stat.edu.uz**, the study identifies key trends in student demographics, institutional preferences, popular academic fields, and the growing internationalization of Uzbek universities.

##  Tech Stack
* **Excel:** Primary tool for data acquisition, cleaning, normalization, and preliminary exploratory data analysis (EDA). All raw data sources are maintained in `.xlsx` format.
* **Power BI:** Utilized to create interactive dashboards to visualize regional distribution and institutional shifts.
* **SQL:** Performed deep-dive queries to identify correlations between regional origins and academic major selection.

##  Key Findings
Based on the analysis of the national datasets, the following insights were identified:

* **Regional Distribution:** The majority of the student population originates from **Qashqadaryo**, **Samarqand**, and **Tashkent City**.
* **Top Institutions:** The highest student enrollment is seen in:
    1. Tashkent State University of Economics (**TSUE**)
    2. International School of Finance and Technology (**ISFT**)
    3. Tashkent International University of Chemistry
* **Market Diversification:** **56%** of students are enrolled in state universities, while **44%** attend private or international institutions.
* **Popular Majors:** The top fields are **Primary Education**, **Medicine**, and **Economics**.
* **Internationalization:** Uzbekistan hosts **17,597 international students**, primarily from **India**, **Turkmenistan**, and **Pakistan**.

##  Project Structure & Files
* `Universities stat project.pbix`: The core Power BI file containing the full data model, relationships, and interactive dashboards.
* `Universities stat project.pbit`: A Power BI Template file for lightweight sharing (contains the report structure without the cached data).
* `Universities stat project.pdf`: A static export of the final dashboard for quick viewing.
* `/data`: Directory containing the source Excel files extracted from stat.edu.uz.

##  Methodology
1. **Data Acquisition:** Extracted raw statistics from the State Committee of the Republic of Uzbekistan on Statistics.
2. **Processing:** Cleaned and formatted data in **Excel** to ensure consistency in regional naming and data types.
3. **Analysis:** Used **SQL** to aggregate data and identify specific trends across demographic segments.
4. **Visualization:** Developed a **Power BI** dashboard to present these findings in an accessible format for stakeholders.
