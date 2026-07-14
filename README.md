# VortexTech AI/ML Internship - Week 1: Data Cleaning & EDA

## Overview
This project completes **Week 1 of the VortexTech AI/ML Internship** (Beginner Track), focusing on **data cleaning and exploratory data analysis** — foundational skills for every AI/ML pipeline.

**Dataset Used**: Titanic Passenger Data (891 rows, 12 columns)

## 📋 Project Contents

### 📊 Main Deliverable
- **`vortextech_aiml_week1_data_cleaning.ipynb`** — Complete Jupyter Notebook with:
  - Data loading and initial exploration
  - Missing value analysis and handling strategies
  - Duplicate row detection
  - Data type conversions and optimization
  - 4+ summary statistics
  - 3 data visualizations
  - Key insights and conclusions

## 🎯 Task Requirements Met

✅ **Dataset Selection**
- Public Titanic dataset (891 rows > 200 minimum)
- Well-documented, beginner-friendly

✅ **Data Cleaning**
- Identified missing values: Age (19.9%), Embarked (0.2%), Cabin (77.1%)
- Filled Age with median (28.0 years) — preserves distribution
- Filled Embarked with mode (Southampton) — most frequent value
- Dropped Cabin & Deck columns (too sparse for analysis)
- No duplicate rows found
- Converted categorical columns for efficiency

✅ **Exploratory Analysis**
- **Statistic 1**: Descriptive statistics (mean, median, std, min, max)
- **Statistic 2**: Class distribution (1st/2nd/3rd class passenger counts)
- **Statistic 3**: Survival rates by gender
- **Statistic 4**: Embarkation port distribution

✅ **Visualizations**
- **Histogram**: Age distribution with mean/median lines
- **Bar Chart**: Survival rate by passenger class with percentages
- **Bonus**: Gender vs survival outcome comparison

✅ **Code Quality**
- Clear markdown cells explaining each step
- Inline comments in code cells
- Well-documented assumptions and decisions
- Professional formatting with titles, labels, and legends

## 📈 Key Findings

1. **Age Profile**: Passengers ranged from 0-80 years; median age 28 years; most concentrated 20-40 years
2. **Class Impact**: First-class passengers had 62% survival vs 24% in third-class (3x difference!)
3. **Gender Bias**: Female passengers 74% survival rate vs males 19% ("Women and children first" policy evident)
4. **Embarkation**: 72% embarked from Southampton, 19% Cherbourg, 9% Queenstown

## 🛠️ Technologies Used

- **Python 3.9+**
- **Pandas** — Data manipulation and cleaning
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical visualizations
- **NumPy** — Numerical operations
- **Jupyter Notebook** — Interactive coding environment

## 🚀 How to Run

### Prerequisites
Ensure Python is installed, then install required packages:
```bash
pip install pandas matplotlib seaborn jupyter numpy
```

### Steps
1. Clone or download this repository
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Open `vortextech_aiml_week1_data_cleaning.ipynb`
4. Run cells sequentially (Shift + Enter)
5. View outputs, visualizations, and insights

### Expected Runtime
~6-8 minutes on standard hardware (includes data loading, cleaning, analysis, and visualization)

## 📊 Dataset Details

**Titanic Passenger Dataset**
- **Source**: Seaborn built-in dataset
- **Rows**: 891 passengers
- **Columns**: 12 (passengerid, survived, pclass, name, sex, age, sibsp, parch, ticket, fare, cabin, embarked)
- **Data Quality Before**: 77% missing in cabin column, 20% in age
- **Data Quality After**: 0% missing values

## 📝 Data Cleaning Decisions

| Column | Issue | Strategy | Justification |
|--------|-------|----------|---------------|
| Age | 177 missing (19.9%) | Fill with median (28.0) | Preserves distribution; robust to outliers |
| Embarked | 2 missing (0.2%) | Fill with mode (S) | Most frequent port; minimal loss |
| Cabin | 687 missing (77.1%) | Drop column | Too sparse; unreliable for analysis |
| Deck | 688 missing (77.2%) | Drop column | Redundant with cabin; too sparse |
| Sex | Wrong type | Convert to category | Memory efficiency |
| Class | Wrong type | Convert to category | Memory efficiency |

## 📚 Learning Outcomes

This project demonstrates:
- Loading and inspecting real-world datasets
- Identifying and handling missing values with justification
- Data type optimization for efficiency
- Statistical summary generation
- Professional data visualization
- Documentation and communication of findings

## 📧 Author

**Muhammad Hanan** | UET Lahore, Narowal Campus | Class of 2027  
*GitHub: abdulhannan7826114-prog*

## 📄 License

Educational use for VortexTech AI/ML Internship Program 2026

---

**Note**: This notebook is ready to submit as Week 1 deliverable. All requirements met and code fully commented.
