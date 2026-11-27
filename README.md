 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:DBCDF0,50:BFE8D5,100:C9E4F7&height=220&section=header&text=South%20Korea%20Demographics&fontSize=34&fontColor=34445C&animation=fadeIn&fontAlignY=38&desc=Exploring%20Demographic%20Patterns%20%7C%202000%E2%80%932022&descAlignY=58&descSize=16" width="100%" />

# 🌸 South Korea Demographic Data Analysis

<img src="https://readme-typing-svg.demolab.com?font=Poppins&weight=500&size=19&duration=3000&pause=1000&color=83A9C9&center=true&vCenter=true&width=650&lines=Exploring+South+Korea's+Demographic+Trends;Analyzing+Births%2C+Deaths+%26+Population+Growth;Discovering+Regional+Patterns+with+Python;Turning+Real-World+Data+into+Insights" alt="Typing SVG" />

<br/>

<img src="https://img.shields.io/badge/Python-Data%20Analysis-B8D8E8?style=for-the-badge&logo=python&logoColor=34445C" />
<img src="https://img.shields.io/badge/Pandas-Data%20Processing-CDBDEB?style=for-the-badge&logo=pandas&logoColor=34445C" />
<img src="https://img.shields.io/badge/Seaborn-Visualization-F6C9D5?style=for-the-badge&logoColor=34445C" />
<img src="https://img.shields.io/badge/Project-EDA-BFE8D5?style=for-the-badge" />

<br/><br/>

**A data-driven exploration of South Korea's demographic changes from January 2000 to June 2022.**

</div>

---

## 📌 Project Overview

This project explores South Korea's demographic dataset using **Exploratory Data Analysis (EDA)** with Python.

The analysis focuses on understanding changes in births, deaths, marriages, divorces, and natural population growth across different regions and time periods.

Through statistical analysis and data visualizations, this project identifies demographic trends, regional differences, and relationships between important population indicators.

### 🎯 Project Objectives

- Understand the structure and characteristics of the dataset.
- Identify missing values and duplicate records.
- Perform descriptive statistical analysis.
- Explore demographic trends over time.
- Compare birth rates and natural growth across regions.
- Analyze relationships between demographic indicators.
- Present meaningful findings through visualizations.

---

## 📊 Dashboard Preview

Explore the interactive demographic dashboard created using **HTML and Plotly**.

<div align="center">

<a href="./DASHBOARD.html">
  <img src="https://img.shields.io/badge/Explore-Interactive%20Dashboard-BFE8D5?style=for-the-badge&logo=plotly&logoColor=34445C" />
</a>

<br/>

*Open the dashboard file locally in a browser to explore its interactive charts.*

</div>

---

## ✨ Key Highlights

<table>
<tr>
<td align="center" width="33%">

### 📁 4,860

**Total Records**

</td>
<td align="center" width="33%">

### 📊 12

**Columns**

</td>
<td align="center" width="33%">

### 🗺️ 18

**Region Categories**

</td>
</tr>
<tr>
<td align="center">

### 📅 22 Years

**2000–2022**

</td>
<td align="center">

### 📈 Monthly

**Data Frequency**

</td>
<td align="center">

### 🐍 Python

**EDA Technology**

</td>
</tr>
</table>

---

## 🔍 Exploratory Data Analysis

### 1. Dataset Structure

- Examined dataset dimensions and column names.
- Checked data types and memory usage.
- Converted the Date column into datetime format.
- Reviewed the first and last records.

### 2. Duplicate Data Analysis

- Checked duplicate rows.
- Checked duplicate Date–Region combinations.
- Evaluated data consistency.

### 3. Missing Value Analysis

- Identified missing values by column.
- Calculated missing value percentages.
- Visualized missing data using bar charts and heatmaps.
- Examined missing values across geographical regions.

**Key observation:** Missing values are concentrated in the Sejong region. Missing demographic measurements were retained without imputation to avoid introducing artificial values.

### 4. Descriptive Statistical Analysis

Calculated:

- Mean
- Median
- Standard Deviation
- Minimum and Maximum
- Quartiles

Analyzed the distribution and variation of demographic indicators.

### 5. Categorical Data Analysis

- Examined categorical columns.
- Analyzed regional record distribution.
- Identified the number of unique regions.

### 6. Demographic Trend Analysis

Explored monthly changes in:

- Birth numbers
- Death numbers
- Natural population growth

### 7. Regional Comparison

Compared average birth rates across regions and examined regional differences in natural population growth rates.

### 8. Correlation Analysis

Used a correlation heatmap to investigate relationships between:

- Birth Rate
- Death Rate
- Marriage Rate
- Divorce Rate
- Natural Growth Rate

---

## 📈 Data Visualizations

| Visualization | Purpose |
|---|---|
| Missing Value Bar Chart | Identify incomplete columns |
| Missing Value Heatmap | Understand missing data patterns |
| Births vs Deaths Trend | Compare monthly demographic changes |
| Natural Growth Trend | Explore population growth and decline |
| Regional Birth Rate Comparison | Compare birth rates across regions |
| Birth Rate Histogram | Understand distribution |
| Correlation Heatmap | Explore variable relationships |
| Regional Box Plot | Compare regional growth distributions |

---

## 💡 Key Findings

### 1. Declining Birth Numbers

South Korea's average monthly births decreased from approximately **53,341 in 2000** to **21,714 in 2021**, representing a decline of approximately **59.3%**.

### 2. Increasing Death Numbers

Average monthly deaths increased from approximately **20,728 in 2000** to **26,481 in 2021**, an increase of approximately **27.8%**.

### 3. Negative Natural Population Growth

South Korea recorded its first negative annual average natural population growth in **2020**, indicating that deaths exceeded births on average.

### 4. Regional Demographic Differences

During August 2012 to June 2022:

- Sejong recorded the highest average birth rate of **11.64**.
- Gangwon-do recorded the lowest average birth rate of **6.08**.

### 5. Strong Correlation

Birth Rate and Natural Growth Rate showed a strong positive correlation of approximately **0.978**.

*Note: Correlation indicates statistical association and does not necessarily imply causation.*

---

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,vscode,github" />

</div>

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive dashboard |
| Jupyter Notebook | Exploratory analysis |
| HTML & CSS | Dashboard presentation |
| GitHub | Project hosting |

---

## 📂 Project Structure

```text
South-Korea-Demographic-Analysis/
│
├── Korean_demographics_2000-2022.csv
│
├── Korean_demographics_2000_2022.ipynb
│
├── DASHBOARD.html
│
├── screenshots/
│   ├── dashboard.png
│   ├── missing_values.png
│   ├── demographic_trends.png
│   ├── correlation_heatmap.png
│   └── regional_analysis.png
│
└── README.md
```

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/PRAJITHAMARY/Korean-Demographics-EDA.git
```

### 2. Navigate to the Project Folder

```bash
cd Korean-Demographics-EDA
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the Notebook

Open `Korean_demographics_2000_2022.ipynb` and run the cells to reproduce the analysis.

---

## 📚 Dataset Information

| Detail | Description |
|---|---|
| Dataset | Korean Demographics (2000–2022) |
| Platform | Kaggle |
| Country | South Korea |
| Time Period | January 2000 – June 2022 |
| Records | 4,860 |
| Columns | 12 |
| Frequency | Monthly |
| Coverage | 17 regions + national aggregate |

**Dataset Source:** [Kaggle – Korean Demographics (2000–2022)](https://www.kaggle.com/datasets/alexandrepetit881234/korean-demographics-20002022)

---

## 🌱 Future Enhancements

- Extend the analysis with more recent demographic data.
- Develop predictive models for demographic trends.
- Explore regional population changes in greater detail.
- Improve dashboard filtering and interactivity.
- Add more advanced statistical analysis.

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Working with real-world datasets.
- Data cleaning and preprocessing.
- Handling missing values.
- Exploratory Data Analysis using Pandas.
- Statistical analysis and interpretation.
- Creating meaningful data visualizations.
- Building an interactive dashboard.
- Communicating insights through data storytelling.

---

<div align="center">

## 👩‍💻 Author

### Prajitha Mary J

**Data Science | Python | Data Analytics**

<a href="https://github.com/PRAJITHAMARY">
  <img src="https://img.shields.io/badge/GitHub-PRAJITHAMARY-CDBDEB?style=for-the-badge&logo=github&logoColor=34445C" />
</a>

<br/><br/>

*Turning Data into Insights, One Project at a Time.* 🌷

### ⭐ If you find this project interesting, consider giving it a star!

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:DBCDF0,50:BFE8D5,100:C9E4F7&height=130&section=footer" width="100%" />
