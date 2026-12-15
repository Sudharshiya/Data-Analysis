# Data-Analysis

A collection of my data analysis, database design, database administration and prediction projects, completed during my Master of Information Technology (Cybersecurity and Data Analysis) at Whitecliffe School of Technology.

| Project | Focus | Tools |
|---|---|---|
| [Retail Sales Prediction](#1-retail-sales-prediction) | Data cleaning, EDA, regression modelling | Python, pandas, scikit-learn |
| [Cinema Booking Database](#2-cinema-booking-database) | ER design and SQL queries | MySQL, MySQL Workbench |
| [SQL Server Database Administration](#3-sql-server-database-administration) | Installation, configuration, security, monitoring | SQL Server 2022, SSMS, SSRS, PowerShell |

## Repository contents

| File | Description |
|---|---|
| `DataAnalysis_1.ipynb` | Jupyter notebook for the retail sales analysis and prediction project |
| `Cinema_Booking_Database_.docx` | Report for the cinema database: design, queries and testing notes |
| `erdfinal.mwb` | MySQL Workbench model file containing the EER diagram |
| `SQL Server Database Administration.pdf` | Step-by-step report of the SQL Server and SSMS practical, plus the DevOps and ITIL research |

---

## 1. Retail Sales Prediction

**File:** `DataAnalysis_1.ipynb`

Predicts item sales from product and store attributes (weight, price, visibility, fat content, category, store size, area, type and store age).

### Workflow

1. **Data cleaning**
   - Converted `OperationYear` to `StoreAge`.
   - Used `describe()` to find negative values and abnormal maximums.
   - Replaced nulls, negatives and IQR outliers with the mean of the valid values.
   - Standardised inconsistent `Fat` labels (for example `LF`, `lowfat` and `reg`).
2. **Univariate analysis:** mean, median, mode, standard deviation, skewness and kurtosis, with histograms and boxplots. Applied a `log1p` transform to reduce right skew in `Visibility` and `Sales`.
3. **Bivariate analysis:** Price, StoreAge and Weight against Sales, and Sales by fat content (violin plot).
4. **Multivariate analysis:** 3D scatter plot (Plotly), a multi-variable scatter plot and a correlation heatmap.
5. **Preprocessing:** category-code encoding for categorical columns and standard scaling for the linear models.
6. **Modelling:** compared five regression models on a 60/20/20 train/validation/test split:
   - Linear Regression
   - Lasso Regression
   - Elastic Net
   - Decision Tree
   - Random Forest

   Models are compared on R², adjusted R², MSE, RMSE and MAE.
7. **Statistical test:** a paired t-test on 5-fold cross-validated squared errors, comparing Linear Regression with the Decision Tree.
8. **Prediction:** the notebook asks you to choose one of the five models, predicts sales for the test dataset, converts predictions back from the log scale and saves them to `test_with_selected_prediction.csv`.

### Results

| Model | R² (validation set) |
|---|---|
| Decision Tree | 0.728 |
| Random Forest | 0.711 |

- The Decision Tree and Random Forest gave the highest R² scores of the five models, so they explain more of the variation in (log-transformed) sales than the linear models.
- Product visibility, store age and the encoded categorical features were the key predictors of sales.
- Together these scores show the model predicts sales well and can support sales forecasting.

### Running the notebook

```bash
pip install pandas numpy scipy scikit-learn matplotlib seaborn plotly jupyter
jupyter notebook DataAnalysis_1.ipynb
```

The notebook reads `train.csv` and `test.csv`, which are not included in this repository. Update the file paths in the first and test-prediction cells to point to your copies.

---

## 2. Cinema Booking Database

**Files:** `erdfinal.mwb`, `Cinema_Booking_Database_.docx`

Design and implementation of a relational database for a cinema booking system, built in MySQL Workbench.

### Database design

- An EER model covering customers, bookings, payments, screenings, staff, theatres, movies and cinema complexes.
- Primary and foreign keys, data types and one-to-many relationships, so each booking links to a customer, a screening and a payment, keeping records consistent and free of duplication.

### Queries

Ten SQL queries across five functions, using `INNER JOIN` and `WHERE` filters:

| Function | Queries |
|---|---|
| Search for cinema | Search by city; search by theatre capacity, city and complex ID |
| Show cinema information | Theatre name and sound system by complex city; theatre name by address |
| Search movie screening | Movie by theatre ID, name and genre; by name, date/time and price |
| Movie schedule | Movie by ID, theatre name and day; movie name by theatre name and date/time |
| Monitor movie screening | Check movies screening on all dates; shortlist movies by price |

The report also documents the requirements and test checks for each query, including valid and invalid inputs, accuracy of results and clear presentation of data.

### Opening the model

Open `erdfinal.mwb` in [MySQL Workbench](https://www.mysql.com/products/workbench/) to view the EER diagram.

---

## 3. SQL Server Database Administration

**File:** `SQL Server Database Administration.pdf`

A practical project setting up and administering SQL Server 2022 in a VMware Windows 10 virtual machine.

### Tasks completed

- **Installation:** SQL Server 2022 Developer Edition, SQL Server Management Studio (SSMS) and SQL Server Reporting Services (SSRS).
- **Configuration:**
  - SQL Server, SQL Server Agent and SSRS services set to start automatically.
  - Memory limits set.
  - Mixed-mode authentication enabled.
  - Remote connections enabled.
  - Backup compression turned on by default.
- **Sample data and queries:** restored the AdventureWorks2022 database, created a view (`Currency region`) from a three-table `INNER JOIN`, and created non-clustered indexes, including one on a foreign key (`StateProvinceID`).
- **Security and recovery:**
  - Created a SQL login and database user with the `db_backupoperator` role.
  - Took a full backup.
  - Set up a server audit and a database audit specification.
  - Built a maintenance plan (integrity check, update statistics, full backup).
- **Monitoring and performance:** Query Store (Overall Resource Consumption report), Performance Dashboard reports, a Performance Monitor data collector set, and turning off auto-shrink with PowerShell.
- **DevOps research:** a written section on the DevOps movement and its goals, its relationship with cloud technology, and a comparison of DevOps and ITIL.

---

## Skills demonstrated

- Data cleaning, exploratory analysis and statistical testing
- Regression modelling and model comparison
- Relational database design and normalisation
- SQL querying (joins, filters, views, indexes)
- Database administration, backup, auditing and performance monitoring

## Author

**Sudharshiya Ganesan**
[LinkedIn](https://www.linkedin.com/in/sudharshiya) | [GitHub](https://github.com/Sudharshiya)
