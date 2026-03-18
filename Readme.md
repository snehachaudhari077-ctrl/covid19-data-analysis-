# COVID-19 Trend Analysis in India

## Project Overview
This project analyzes COVID-19 case data across Indian states using Python to identify regional trends, recovery rates, and mortality patterns.

## Dataset Source
Public COVID-19 dataset obtained from Kaggle compiled using Indian health ministry reports.

## Tools Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Preprocessing
Before performing the analysis, several data cleaning steps were applied to ensure consistency and accuracy:
- Removed special characters from state names (e.g., `***`).
- Trimmed extra spaces from state labels.
- Corrected spelling inconsistencies such as `Karanataka` → `Karnataka`.
- Merged legacy Union Territory entries (`Dadra and Nagar Haveli`, `Daman & Diu`) into the unified administrative region `Dadra and Nagar Haveli and Daman and Diu`.
- Removed non-geographic entries such as `Unassigned` and `Cases being reassigned to states`.
- Filtered out rows with zero confirmed cases to avoid invalid rate calculations.
- Converted the `Date` column to datetime format for time-based analysis.

## Key Analyses
- State-wise COVID case comparison
- Monthly COVID case trend analysis
- Recovery rate analysis
- Death rate analysis

## Visualizations

### Monthly COVID-19 Case Trend

![Monthly COVID Trend](visuals/monthly_covid_trend.png)

The line chart illustrates the monthly trend of COVID-19 cases in India. A significant rise in cases can be observed during the mid-year months, indicating the presence of a pandemic wave followed by a decline.

---

### Top 10 States with Highest COVID-19 Cases

![Top States Cases](visuals/top_states_cases.png)

This bar chart shows the states with the highest number of confirmed COVID-19 cases. Maharashtra recorded the highest case count, followed by Kerala and Karnataka, indicating that certain regions experienced a higher spread of infections.

---

### Top 10 States by Average Recovery Rate

![Average Recovery Rate](visuals/top_states_avg_recovery_rate.png)

This visualization compares the recovery rates across different states. Most states demonstrate recovery rates above 80%, suggesting effective treatment strategies and improved healthcare response during the pandemic.

---

### Top 10 States by COVID-19 Death Rate

![Death Rate by State](visuals/top_states_death_rate.png)

The horizontal bar chart highlights the variation in mortality rates across states. Some states such as Punjab and Gujarat recorded relatively higher death rates, indicating regional differences in healthcare response and case severity.


### Excel Analysis and Power BI Dashboard

![Power BI Dashboard](visuals/powerbi_dashboard.png)
- Excel was used to review the cleaned dataset, verify totals for confirmed, recovered, and death cases, and organize the data structure for visualization.
- The Power BI dashboard highlights overall COVID-19 trends in India through KPI indicators, state-wise case comparisons, and time-based case progression.
- The visualizations reveal that states such as Maharashtra and Kerala recorded the highest confirmed case counts.
- Interactive filtering in the dashboard allows exploration of case trends across different dates and regions.




## Key Insights
- Monthly analysis reveals a sharp spike in COVID-19 cases around the mid-year period, indicating the presence of pandemic waves followed by a decline in cases.
- Certain states such as Maharashtra, Kerala, and Karnataka recorded significantly higher COVID-19 case counts compared to other regions, indicating uneven geographic spread of the virus.
- Recovery rates remained consistently high across most states, with some states achieving recovery percentages above 90%.
- Mortality rates varied across regions, with states such as Punjab and Gujarat experiencing higher death rates compared to others.

## Author

Sneha Chaudhari  
Aspiring Data Analyst | MMS (IT) Student  

- Interested in data analytics, business insights, and problem-solving  
- Actively building projects in SQL, Power BI, and Python 


