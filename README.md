# Customer Churn & Revenue Intelligence

An end-to-end data analytics project that explores customer churn patterns in a telecommunications dataset and presents the findings through an interactive Power BI dashboard.

## Project Overview

Customer churn occurs when customers stop using a company's services. Understanding churn helps a business identify customer groups that may need attention and make better retention decisions.

This project uses Python for data cleaning and exploratory data analysis (EDA), and Power BI to present customer, churn, and billing patterns in an interactive dashboard.

## Business Objectives

- Measure the overall customer churn and retention rates.
- Compare churn across contract types, payment methods, and internet services.
- Explore churn patterns across customer tenure groups.
- Compare average monthly charges for customers who churned and those who stayed.
- Build an interactive dashboard with filters for customer segments.

## Dataset

**File:** `Telco-Customer-Churn.csv`

The dataset contains **7,043 customer records and 21 columns**.

It includes customer details, subscribed services, contract and payment information, monthly charges, total charges, and the churn outcome.

Place the CSV file in the `dataset/` folder before running the notebook.

## Tools and Technologies

- **Python**
- **Pandas** – data loading, cleaning, and analysis
- **NumPy** – numerical operations
- **Matplotlib** – data visualisation
- **Seaborn** – exploratory visualisation
- **Jupyter Notebook** – analysis environment
- **Power BI Desktop** – interactive dashboard

## Project Structure

```text
Customer_Churn_Analytics/
│
├── dataset/
│   └── Telco-Customer-Churn.csv
│
├── notebooks/
│   └── Customer_Churn_Full_Analysis.ipynb
│
├── powerbi/
│   └── Customer_Churn_Dashboard.pbix
│
├── screenshots/
│   └── Dashboard.png
│
├── README.md
└── requirements.txt
```

## Project Workflow

### 1. Data Loading

Loaded the Telco customer churn CSV file into a Pandas DataFrame and reviewed the first rows, dataset dimensions, column names, and data types.

### 2. Data Cleaning

The cleaning work included:

- Checking missing values and duplicate records.
- Converting `TotalCharges` to a numeric column.
- Identifying 11 blank `TotalCharges` values after conversion.
- Filling those missing values with the median (`1397.475`).
- Reviewing column data types after cleaning.

No duplicate records were found in the dataset.

### 3. Exploratory Data Analysis

Analysed churn distribution and compared churn across customer groups, including:

- Contract type
- Payment method
- Internet service
- Gender
- Senior citizen status
- Customer tenure

### 4. Power BI Dashboard

Created an interactive dashboard titled **Customer Churn & Revenue Intelligence**.

Dashboard components include:

**KPI cards**
- Total Customers
- Churned Customers
- Churn Rate
- Retention Rate

**Customer analysis charts**
- Customer Churn by Contract Type
- Customer Churn by Payment Method
- Customer Churn by Internet Service
- Customer Churn by Tenure Group

**Billing analysis charts**
- Average Monthly Charges by Churn Status
- Monthly Billing Value by Customer Status

**Interactive slicers**
- Contract
- Gender
- Internet Service
- Senior Citizen

## Key Findings

The following results were calculated during the analysis of the dataset:

| Metric | Result |
|---|---:|
| Total customers | 7,043 |
| Churned customers | 1,869 |
| Retained customers | 5,174 |
| Churn rate | 26.54% |
| Retention rate | 73.46% |

### Churn by customer segment

| Segment | Churn rate |
|---|---:|
| Month-to-month contract | 42.71% |
| One-year contract | 11.27% |
| Two-year contract | 2.83% |
| Electronic check payment | 45.29% |
| Mailed check payment | 19.11% |
| Bank transfer (automatic) | 16.71% |
| Credit card (automatic) | 15.24% |
| Fiber optic internet | 41.89% |
| DSL internet | 18.96% |
| No internet service | 7.40% |

### Business Interpretation

- Month-to-month customers had a higher churn rate than customers on one-year or two-year contracts.
- Customers using electronic check had the highest churn rate among the listed payment methods.
- Fiber optic customers had a higher churn rate than DSL customers and customers without internet service.
- These patterns can help a business decide which customer segments to investigate when planning retention activities.

These are observed associations in this dataset. They do not, by themselves, establish why customers churn.

## How to Run the Project

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd Customer_Churn_Analytics
```

Replace `<your-github-repository-url>` with the URL of your GitHub repository.

### 2. Create and activate a virtual environment (optional)

```bash
python -m venv venv
```

On Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

Start Jupyter:

```bash
jupyter notebook
```

Open:

```text
notebooks/Customer_Churn_Full_Analysis.ipynb
```

Make sure the dataset is available at the path used in the notebook. If necessary, update the CSV path to:

```python
df = pd.read_csv("../dataset/Telco-Customer-Churn.csv")
```

### 5. Open the Power BI dashboard

Open `powerbi/Customer_Churn_Dashboard.pbix` using Power BI Desktop.

If Power BI asks for the dataset location, reconnect it to the CSV file in the `dataset/` folder and refresh the data.

## Requirements

The Python packages used in the analysis are listed in `requirements.txt`. The notebook requires Python and Jupyter Notebook. Power BI Desktop is required to open and interact with the `.pbix` dashboard.

## Dashboard Screenshot

Add your final Power BI dashboard screenshot to `screenshots/Dashboard.png`. You can then display it here by keeping the following Markdown:

```markdown
![Customer Churn Dashboard](screenshots/Dashboard.png)
```

## Limitations

- The analysis describes patterns in the supplied dataset; it does not prove that a particular service or payment method causes churn.
- The monthly billing measures represent the sum of customer `MonthlyCharges` in each group. They should not be interpreted as recognised revenue or confirmed financial loss.
- The results depend on the dataset and its cleaning choices.

## Future Improvements

- Build a churn prediction model and evaluate it on a separate test set.
- Identify the strongest churn indicators using suitable statistical or machine-learning methods.
- Add more detailed customer lifetime value and retention analysis, if the required data is available.
- Improve dashboard navigation and add further business-focused measures.

## Author

**Bhavya Mehta**  
B.Tech – Computer Science and Engineering (AIML)

---

*This project was developed for learning and portfolio purposes.*
