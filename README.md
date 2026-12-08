# 📊 Workforce Intelligence & HR Analytics

### Employee Lifecycle • Compensation • Performance • Retention

&#x20; Turning Employee Data into Workforce Intelligence and Strategic HR Decisions.

---

## 🎯 Project Overview

Workforce Intelligence & HR Analytics is an end-to-end Human Resources analytics project designed to transform employee-level data into meaningful insights for workforce planning, employee retention, compensation monitoring, performance management, and strategic HR decision-making.

The project examines the employee lifecycle, from recruitment and workforce composition to compensation, engagement, performance, absenteeism, and employee exits.

Using Python, Pandas, exploratory data analysis, statistical techniques, data validation, and Power BI, the analysis evaluates workforce patterns, identifies potential retention risks, investigates salary distribution, and assesses the reliability of employee records.

Beyond descriptive reporting, the project incorporates data profiling, validation rules, anomaly detection, metric definitions, and business recommendations to demonstrate how HR analytics can improve workforce visibility and support evidence-based management decisions.

**The central objective is to move HR reporting beyond headcount tracking towards workforce intelligence: understanding not just who works in an organisation, but how workforce composition, employee experience, compensation, and retention patterns influence organisational performance.**

---

## 🎯 Project at a Glance

| 🔍 Analytical Focus      | 💡 Business Value                            |
| :----------------------- | :------------------------------------------- |
| Workforce Composition    | Organisational workforce visibility          |
| Employee Lifecycle       | Retention and turnover insights              |
| Compensation Analytics   | Salary distribution and exception monitoring |
| Performance Analytics    | Employee performance and engagement insights |
| Data Quality             | Reliable and consistent HR reporting         |
| HR Business Intelligence | Evidence-based workforce decisions           |

---

## 💼 Business Problem

Organisations generate substantial amounts of employee data across recruitment, payroll, performance reviews, engagement surveys, attendance, and employee termination records.

However, having employee information does not automatically translate into meaningful workforce intelligence.

Without structured analysis, HR and business leaders may struggle to answer critical questions:

- How is the workforce distributed across departments, positions, and employment categories?
- Which departments account for the largest share of employee exits?
- At what stages of the employee lifecycle are employees more likely to leave?
- What are the most frequently recorded reasons for employee termination?
- How does compensation vary across departments and job positions?
- Are there potential salary anomalies that require further investigation?
- How do performance ratings, engagement scores, and employee satisfaction vary across the workforce?
- Which recruitment channels contribute to employee acquisition?
- Are employee records sufficiently accurate and consistent to support reliable HR reporting?

This project addresses these questions by combining workforce analytics, data quality assessment, statistical analysis, and business intelligence to establish a more reliable foundation for HR decision-making.

---

## 🎯 Project Objectives

The analysis was structured around the following objectives:

1. **Workforce Composition:** Evaluate employee distribution across departments, job positions, employment statuses, and demographic categories.

2. **Employee Lifecycle & Retention:** Examine employee tenure, termination patterns, recorded exit reasons, and historical headcount movements to identify areas requiring retention intervention.

3. **Compensation Analysis:** Assess salary distributions, average and median salary values, departmental salary concentration, position-level compensation patterns, and potential statistical outliers.

4. **Performance & Engagement:** Explore employee performance scores, engagement survey results, satisfaction ratings, absenteeism, lateness, and special project participation.

5. **Recruitment Analytics:** Analyse recruitment sources and understand how employee acquisition channels contribute to workforce composition.

6. **Data Quality & Integrity:** Identify duplicate employee identifiers, repeated names, missing values, invalid records, and inconsistencies in employment status and termination information.

7. **Business Intelligence:** Develop reliable workforce metrics and translate analytical findings into management recommendations and dashboard reporting requirements.

---

## 🛠️ Technology & Tools


| Technology       | Application                                                   |
| :--------------- | :------------------------------------------------------------ |
| Python           | Data processing, analytical workflows, and validation         |
| Pandas           | Data manipulation, profiling, aggregation, and transformation |
| NumPy            | Numerical operations and statistical calculations             |
| Matplotlib       | Data visualisation                                            |
| Seaborn          | Statistical visualisation                                     |
| SQL              | Relational data analysis and querying                         |
| Power BI         | Workforce KPI reporting and business intelligence             |
| Jupyter Notebook | Interactive analysis and documentation                        |

---

## 📂 Dataset Overview

The project uses the `HRDataset_v14` dataset, containing employee-level records from a fictional organisation.

| Dataset Attribute | Description        |
| :---------------- | :----------------- |
| Dataset           | HRDataset_v14.csv  |
| Total Records     | 311 employees      |
| Total Columns     | 38 attributes      |
| Data Format       | CSV                |
| Data Granularity  | Employee-level     |
| Data Type         | Structured HR data |

### Key Data Attributes

| Category                  | Key Attributes                                            |
| :------------------------ | :-------------------------------------------------------- |
| Employee Identification   | EmpID, Employee_Name, First Name, Last Name               |
| Workforce Composition     | Department, Position, EmploymentStatus, State             |
| Employment Lifecycle      | DateofHire, DateofTermination, Termd, TermReason          |
| Compensation              | Salary                                                    |
| Recruitment               | RecruitmentSource, FromDiversityJobFairID                 |
| Performance               | PerformanceScore, PerfScoreID, LastPerformanceReview_Date |
| Engagement & Satisfaction | EngagementSurvey, EmpSatisfaction                         |
| Attendance                | Absences, DaysLateLast30                                  |
| Management Structure      | ManagerName, ManagerID                                    |
| Employee Demographics     | Sex, DOB, MaritalDesc, CitizenDesc, RaceDesc              |

The combination of these attributes enables analysis across workforce composition, employee retention, compensation, recruitment effectiveness, and employee experience.

---

## 🔄 Analytical Workflow

The project follows a structured analytical workflow, moving from raw employee records to validated workforce insights.

```mermaid
flowchart TD
    A["📁 HR Employee Dataset"] --> B["🔍 Data Profiling"]
    B --> C["🧹 Data Cleaning & Validation"]
    C --> D["📊 Exploratory Data Analysis"]

    D --> E["👥 Workforce Composition"]
    D --> F["🔄 Employee Lifecycle"]
    D --> G["💰 Compensation Analysis"]
    D --> H["⭐ Performance & Engagement"]
    D --> I["🎯 Recruitment Analytics"]

    E --> J["📈 Workforce Intelligence"]
    F --> J
    G --> J
    H --> J
    I --> J

    J --> K["💡 Business Insights"]
    K --> L["🎯 Strategic HR Recommendations"]
```

---

## 🔬 Analytical Methodology

### 1. Data Ingestion & Profiling

The HR dataset was loaded into Python for initial inspection and assessment.

Activities included:

- Dataset dimensionality assessment.
- Column identification and data type inspection.
- Missing-value assessment.
- Examination of numerical and categorical attributes.
- Initial review of employee identifiers and employment records.
- Assessment of data suitability for downstream analysis.

The initial dataset contained 311 employee records across 38 columns.

### 2. Data Cleaning & Quality Validation

Data integrity was assessed before interpreting workforce metrics.

Key validation areas included:

- Employee identifier uniqueness and duplicate detection.
- Repeated employee names and potential identity inconsistencies.
- Missing management identifiers.
- Employment status and termination flag reconciliation.
- Validation of termination dates against employment status.
- Salary completeness and non-negative value checks.
- Standardisation of categorical values and inconsistent labels.
- Validation of date fields used in employee tenure calculations.

Particular attention was given to the relationship between `EmploymentStatus`, `Termd`, and `DateofTermination`.

These fields must be logically consistent to prevent errors in active headcount, employee exits, and workforce movement reporting.

### 3. Workforce Composition Analysis

The workforce structure was examined to understand how employees are distributed across the organisation.

Areas investigated included:

- Department-level headcount distribution.
- Position-level workforce concentration.
- Active versus terminated employee composition.
- Employee distribution across demographic categories.
- Workforce concentration across departments and job roles.

This analysis provides a baseline for workforce planning and resource allocation.

### 4. Employee Lifecycle & Retention Analysis

Employee lifecycle analysis focused on understanding historical workforce movements and employee exits.

The analysis examined:

- Employee tenure and length of service.
- Recorded termination reasons.
- Department-level exit concentration.
- Historical headcount movements.
- Distribution of employee exits across tenure bands.
- Differences in workforce retention patterns across organisational units.

The objective was to identify where retention investigations should be prioritised and which employee lifecycle stages require closer attention.

### 5. Compensation & Salary Distribution Analysis

Compensation analysis examined the distribution of recorded salary values across departments and positions.

The analytical approach included:

- Total recorded salary values.
- Mean and median salary.
- Minimum and maximum salary.
- Department-level salary concentration.
- Position-level salary concentration.
- Identification of potential statistical outliers using the Interquartile Range (IQR) method.

Potential outliers were flagged for investigation rather than automatically removed, recognising that differences in seniority, responsibilities, and specialist skills can produce legitimate salary variations.

### 6. Performance, Engagement & Attendance Analysis

Employee experience and performance indicators were examined using the available survey and operational records.

The analysis considered:

- Employee performance score distribution.
- Engagement survey scores.
- Employee satisfaction ratings.
- Absenteeism patterns.
- Days late within the last 30 days.
- Special project participation.

These indicators provide additional context for understanding workforce experience and identifying areas that may warrant further HR investigation.

### 7. Recruitment Source Analysis

Recruitment channels were examined to understand how employees entered the organisation.

The analysis considered recruitment source distribution and its contribution to workforce acquisition.

This provides a foundation for evaluating recruitment channel performance, although actual recruitment ROI would require additional information such as hiring costs, time-to-fill, and subsequent employee performance.

### 8. Business Interpretation & Recommendations

The final stage translated analytical results into management-oriented observations and recommendations.

Rather than treating every statistical relationship as a causal explanation, the analysis distinguishes between observed workforce patterns, potential areas of concern, and issues requiring additional investigation.

---

## 📊 Key Findings & Business Insights

The analysis of 311 employee records produced several important workforce observations.

### 1. Workforce Composition & Departmental Concentration

- The organisation has 311 employee records, comprising 207 active employees and 104 terminated employees.
- Production represents 67.20% of the employee register, making it the largest department by workforce concentration.
- Production also accounts for the largest share of recorded employee exits, representing 79.81% of all exits.

**Business implication:** Production should be prioritised in workforce planning and retention investigations. However, its large share of exits must be interpreted alongside its considerably larger workforce.

### 2. Employee Tenure & Retention

- The median employee tenure before termination is approximately 3.4 years.
- Approximately 66.34% of dated employee exits occurred between one and five years of tenure.
- Leading recorded termination reasons include:
  - Another position.
  - Unhappy.
  - More money.
  - Career change.
  - Hours.

**Business implication:** The one-to-five-year employee lifecycle represents an important period for further retention investigation. Career progression, compensation, working conditions, onboarding, and employee experience should be evaluated during this period.

### 3. Compensation & Salary Distribution

- Total recorded salary values amount to 21,465,433.
- Average recorded salary is approximately 69,020.68.
- Median recorded salary is 62,810.
- Recorded salaries range from 45,046 to 250,000.
- The IQR method identified 29 potential salary outliers requiring further investigation.

Departmental observations:

- Production accounts for 58.37% of total recorded salary values across 209 employees.
- IT/IS accounts for 22.61% of total recorded salary values across 50 employees.
- IT/IS has a higher mean salary of approximately 97,064.64 compared with Production's 59,953.55.
- Production Technician I and II collectively account for 52.67% of total recorded salary values.

**Business implication:** Production has the largest salary concentration primarily because it employs the largest proportion of the workforce. IT/IS has a higher average salary profile, potentially reflecting differences in job mix and skill requirements.

The flagged salary records should be reviewed against job levels and responsibilities before any compensation adjustments are considered.

### 4. HR Data Integrity

The data quality assessment identified issues requiring attention before the dataset can serve as a fully reliable HR reporting source.

Notable observations include:

- Eight missing ManagerID values.
- Potential employee identifier and name inconsistencies requiring validation.
- Employment status and termination information requiring reconciliation.
- A need for consistent termination reason categorisation.

**Business implication:** Workforce intelligence depends on reliable underlying records. Inconsistent employee status and termination information can distort headcount, attrition, and employee lifecycle metrics.

---

## 📌 Key Workforce Metrics

| Metric                 |        Result | Insight                            |
| :--------------------- | ------------: | :--------------------------------- |
| Total Employee Records |       **311** | Workforce dataset                  |
| Active Employees       |       **207** | Active employee records            |
| Terminated Employees   |       **104** | Historical termination records     |
| Production Workforce   |    **67.20%** | Largest departmental concentration |
| Median Exit Tenure     | **3.4 Years** | Median tenure among dated exits    |
| Salary Outlier Flags   |        **29** | Records requiring further review   |
| Missing Manager IDs    |         **8** | Management data quality gaps       |

> **Key Insight:** Employee exits are concentrated within the Production department, while approximately 66.34% of dated exits occurred between one and five years of tenure. These patterns provide a basis for targeted retention investigations.

---

## 🎯 Management Recommendations

Based on the analytical findings, the following recommendations were developed.

| Priority Area        | Recommendation                                                                                                  | Expected Business Value                            |
| :------------------- | :-------------------------------------------------------------------------------------------------------------- | :------------------------------------------------- |
| Production Retention | Investigate exit patterns across Production roles, including working hours, supervisor context, and tenure.     | Better-targeted retention interventions            |
| Employee Experience  | Standardise exit interview categories and investigate recurring reasons for leaving.                            | Improved visibility into employee turnover drivers |
| Employee Lifecycle   | Strengthen onboarding, career development, training, and internal mobility during the first five years.         | Improved employee retention and progression        |
| Attrition Reporting  | Calculate period-specific attrition using exits divided by average headcount.                                   | More reliable workforce performance measurement    |
| Compensation         | Review salary differences within comparable positions, levels, and tenure bands.                                | More consistent compensation oversight             |
| Management Analytics | Investigate manager-level workforce patterns with appropriate team-size and role context.                       | Better workforce management insights               |
| Data Governance      | Strengthen employee ID validation, management records, employment status checks, and termination data controls. | Improved HR data reliability                       |
| Workforce Planning   | Establish monthly reporting for headcount, recruitment, exits, attrition, and salary distribution.              | Better workforce planning and resource allocation  |

---

## ⚠️ Analytical Considerations & Limitations

To ensure responsible interpretation of the results, the following limitations are recognised:

1. **Dataset Scope:** The analysis uses 311 employee-level records from a fictional organisation. Findings should not be generalised to other organisations without additional evidence.

2. **Attrition Measurement:** The proportion of terminated employees in the dataset is not equivalent to an annual attrition rate. A reliable period-specific attrition calculation requires employee exits and average headcount over the same reporting period.

3. **Historical Headcount:** Reconstructed historical headcount trends depend on employment dates and status assumptions. These should be clearly documented.

4. **Compensation Context:** The dataset does not establish salary currency, payment frequency, or external market benchmarks. Recorded salary values should not be interpreted as verified annual payroll expenditure or definitive market compensation levels.

5. **Salary Outliers:** Statistical outliers are review flags, not automatic data errors. Differences in job responsibilities, seniority, and specialist requirements must be considered.

6. **Causality:** Observed relationships between tenure, engagement, performance, compensation, and employee exits do not independently establish causation.

7. **Data Quality:** The employment status reconciliation logic requires correction and revalidation before all resulting status-dependent metrics can be treated as final.

---

## 📁 Repository Structure

```text
Workforce-Intelligence-HR-Analytics-Employee-Lifecycle-Compensation-and-Performance-Analysis/
│
├── Dataset/
│   └── HRDataset_v14.csv
│
├── Notebook/
│   └── Workforce_Observations_Conclusion_Recommendations.ipynb
│
├── output/
│   └── Generated analytical outputs and validation results
│
├── README.md
└── .gitignore
```

*The structure above represents the intended project organisation. Remove or rename placeholder folders and files to match the actual repository contents.*

---

## ⚙️ How to Run the Project

### Prerequisites

- Python 3.9 or later
- Jupyter Notebook or JupyterLab
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/bamzyyyy/Workforce-Intelligence-HR-Analytics-Employee-Lifecycle-Compensation-and-Performance-Analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd Workforce-Intelligence-HR-Analytics-Employee-Lifecycle-Compensation-and-Performance-Analysis
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 6. Run the Analysis

Navigate to:

```text
Notebook/
```

Open:

```text
Workforce_Observations_Conclusion_Recommendations.ipynb
```

Execute the notebook cells sequentially.

Ensure that the dataset path in the notebook points to the local `Dataset/HRDataset_v14.csv` file.

---

## 🚀 Future Enhancements

Potential extensions to the project include:

- Development of an interactive Power BI HR executive dashboard.
- Implementation of a structured SQL analytics layer for reusable workforce reporting.
- Creation of a dimensional data model for employee, department, position, and date analysis.
- Development of automated HR data quality checks.
- Implementation of monthly and quarterly attrition tracking.
- Cohort-based employee retention analysis.
- Compensation benchmarking using validated external salary data.
- Recruitment channel effectiveness analysis using hiring cost and employee performance data.
- Predictive employee attrition modelling, subject to adequate historical data and appropriate validation.
- Automated refresh and reporting workflows.

---

## 💼 Business Value

This project demonstrates how structured HR analytics can support organisational decision-making through:

- Improved workforce visibility across departments and job positions.
- Identification of employee retention patterns and areas requiring intervention.
- Better understanding of compensation distribution and potential exceptions.
- More consistent employee lifecycle and workforce KPI reporting.
- Stronger HR data quality and validation practices.
- Evidence-based recommendations for workforce planning and employee experience management.

The broader objective is to demonstrate how HR data can move beyond administrative recordkeeping and become a strategic resource for understanding workforce behaviour, identifying organisational risks, and supporting management decisions.

---

## 👨‍💻 Author

**Aminu Oluwarotimi Desmond**

Data & Strategy Analyst | Business Intelligence | Data Analytics | Analytics Engineering

---

## 🙌 Acknowledgements

The project uses the HRDataset_v14 employee dataset for educational and analytical purposes.

The analysis is intended to demonstrate practical applications of data analytics, workforce intelligence, and business intelligence in Human Resource Management.

*This project is developed for portfolio and learning purposes. All findings and recommendations should be interpreted within the scope and limitations of the underlying dataset.*
