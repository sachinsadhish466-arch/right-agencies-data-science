\# Right Agencies — Building Materials Sales Analytics \& Quantity Prediction



\## Project Overview



An end-to-end Data Science and Business Analytics project focused on

analyzing building-material sales transactions and developing a

machine-learning solution for order quantity prediction.



\## Business Objective



The objective is to transform historical sales data into actionable

insights that can support demand analysis, inventory planning,

procurement, and business decision-making.



\## Dataset



The project contains approximately 5,000 sales transactions covering

22 building-material products.



The original business dataset is not included in the public repository

to protect confidential customer and business information.



\## Data Science Workflow



\- Data Cleaning

\- Exploratory Data Analysis

\- Statistical Analysis

\- Hypothesis Testing

\- Feature Engineering

\- Regression Modeling

\- Cross-Validation

\- Time-Based Validation

\- Target Leakage Detection

\- Error Analysis

\- Business Recommendations



\## Machine Learning Models



\- Linear Regression

\- Random Forest

\- Gradient Boosting



\## Final Model Performance



The final leakage-free model was evaluated using time-based validation.



\- R²: 0.5817

\- MAE: 291.56 units

\- RMSE: 550.98 units



\## Key Data Science Finding



An initial model achieved a higher R² after including `Order\_Type`.



Further investigation showed that `Order\_Type` was derived from

`Quantity`, the target variable.



This was identified as target leakage and the feature was removed from

the final model.



\## Business Applications



\- Demand analysis

\- Inventory planning

\- Procurement planning

\- Product performance analysis

\- Customer analytics

\- Revenue and profitability analysis



\## Technologies



\- Python

\- Pandas

\- NumPy

\- Scikit-learn

\- Matplotlib

\- Seaborn

\- SciPy

\- Jupyter Notebook

\- Git

\- GitHub



\## Project Structure



```text

data/                  → Private dataset (not uploaded)

notebooks/             → Data Science analysis notebooks

README.md              → Project documentation

requirements.txt       → Python dependencies

.gitignore             → Files excluded from Git

