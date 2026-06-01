# HR Data Analysis — Multinational Company
Exploratory data analysis of a 2-million-record HR dataset from a multinational company. Uncovers workforce patterns across departments, geographies, salary structures, performance ratings, and attrition using Python, Pandas, Matplotlib, and Seaborn.

---

## 📋 Business Questions Answered

| # | Question |
|---|----------|
| 1 | What is the distribution of Employee Status (Active, Resigned, Retired, Terminated)? |
| 2 | What is the distribution of work modes (On-site, Remote)? |
| 3 | How many employees are there in each department? |
| 4 | What is the average salary by Department? |
| 5 | Which job title has the highest average salary? |
| 6 | What is the average salary in different Departments based on Job Title? |
| 7 | How many employees Resigned & Terminated in each department? |
| 8 | How does salary vary with years of experience? |
| 9 | What is the average performance rating by department? |
| 10 | Which Country has the highest concentration of employees? |
| 11 | Is there a correlation between performance rating and salary? |
| 12 | How has the number of hires changed over time (per year)? |
| 13 | Compare salaries of Remote vs. On-site employees — is there a significant difference? |
| 14 | Find the top 10 employees with the highest salary in each department. |
| 15 | Identify departments with the highest attrition rate (Resigned %). |

---

## 📊 Dataset

| Feature | Details |
|---------|---------|
| **Source** | MNC HR Records (Data Science Lovers) |
| **Records** | 2,000,000 employees |
| **Features** | 12 columns |
| **File** | `HR_Data_MNC_Data Science Lovers.csv` |

**Columns:**

| Column | Type | Description |
|--------|------|-------------|
| `Employee_ID` | str | Unique employee identifier |
| `Full_Name` | str | Employee full name |
| `Department` | str | Department assigned to |
| `Job_Title` | str | Employee role/position |
| `Hire_Date` | date | Date of joining |
| `Location` | str | Country of work |
| `Performance_Rating` | int | Performance score |
| `Experience_Years` | int | Years of professional experience |
| `Status` | str | Active / Resigned / Retired / Terminated |
| `Work_Mode` | str | On-site / Remote |
| `Salary_INR` | int | Annual salary in Indian Rupees |

---

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/aminuambursa/HR-Data-Analysis.git
   cd HR-Data-Analysis
   ```

2. **Install dependencies**
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook "Project - HR Data Analysis with Python.ipynb"
   ```

---

## 📈 Usage

### Run the Full Analysis
Open and run all cells in:
```
Project - HR Data Analysis with Python.ipynb
```

### Key Analytical Sections

1. **Data Loading & Cleaning**
   ```python
   import pandas as pd
   df = pd.read_csv("HR_Data_MNC_Data Science Lovers.csv")
   df.drop('Unnamed: 0', axis=1, inplace=True)
   df['Hire_Date'] = pd.to_datetime(df['Hire_Date'])
   ```

2. **Employee Status Distribution**
   ```python
   status = df['Status'].value_counts()
   status.plot(kind='pie', autopct='%1.1f%%')
   ```

3. **Salary vs Experience Analysis**
   ```python
   import seaborn as sns
   sns.barplot(x='Experience_Years', y='Salary_INR', data=df)
   ```

4. **Attrition Rate by Department**
   ```python
   attrition = df[df['Status'] == 'Resigned'].groupby('Department').size()
   total = df.groupby('Department').size()
   attrition_rate = (attrition / total * 100).sort_values(ascending=False)
   ```

---

## 🔬 Methodology

### Data Cleaning
- Removed unnamed index column from raw CSV
- Converted `Hire_Date` to datetime for time-series analysis
- Validated unique values in categorical columns (Status, Work_Mode, Department)

### Exploratory Data Analysis
- **Univariate**: Distribution of status, work mode, experience years
- **Bivariate**: Salary vs department, salary vs experience, performance vs salary
- **Time-series**: Annual hiring trends using `Hire_Date`
- **Geographic**: Employee concentration by country/location
- **Attrition**: Resignation and termination rates per department

### Visualization Techniques
- Pie charts — status and work mode distributions
- Bar/count plots — department headcounts, salary comparisons
- Line charts — year-over-year hiring trends
- Heatmaps — correlation matrix (performance vs salary)
- Grouped bar charts — salary by department and job title

---

## 📚 Dependencies

```
pandas
matplotlib
seaborn
jupyter
```

Install all:
```bash
pip install pandas matplotlib seaborn jupyter
```

---

## 📁 Project Structure

```
HR-Data-Analysis/
│
├── Project - HR Data Analysis with Python.ipynb   # Main analysis notebook
├── HR_Data_MNC_Data Science Lovers.csv            # Dataset (2M records)
├── DSL - Notes and Courses.pdf                    # Reference notes
└── README.md
```

---

## 🤝 Contributing

Open issues or pull requests for improvements, additional questions, or alternative visualizations.

---

## 📄 License

Available for academic and portfolio purposes. Cite appropriately if reused.

---

## 📧 Contact

**Aminu Musa Ambursa**
- GitHub: [@aminuambursa](https://github.com/aminuambursa)
- Email: princehaifan007@gmail.com

---

> **Dataset Note:** The CSV file contains 2 million records. Ensure sufficient RAM (8GB+ recommended) before running the full notebook.
