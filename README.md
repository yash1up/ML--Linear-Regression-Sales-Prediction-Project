# ML--Linear-Regression-Sales-Prediction-Project
Market Campaign Sales Prediction | Linear Regression
Project Overview
This project uses Linear Regression to predict sales from market campaign and business-related features. The notebook follows a complete machine-learning workflow, from exploratory data analysis and data preprocessing to model training, evaluation, diagnostic testing, and business interpretation.

The goal is to understand which campaign-related factors are associated with sales and build a regression model that can estimate sales on unseen data.
Objectives
- Explore the sales dataset and understand its structure.
- Identify missing values, duplicate records, outliers, and skewness.
- Prepare numerical and categorical features for machine learning.
- Study relationships between campaign variables and sales.
- Build and evaluate a Linear Regression model.
- Check important linear-regression assumptions.
- Translate model findings into practical business insights.
Dataset
The notebook reads a CSV file named market_sales - LMS.csv.

The target variable is:
- Sales — the value the model is trained to predict.
The notebook analyses features including campaign/marketing spend, website traffic, conversion rate, discount offers, product category, region, and customer segment. The exact columns depend on the supplied CSV.
Dataset note: The CSV is not included with this notebook. Add the dataset to your project (if you are permitted to share it) or update the data-loading cell to point to your local dataset. Avoid committing private or licensed data to GitHub.

Tools and Libraries
- Python
- Jupyter Notebook
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- SciPy
- statsmodels
Project Workflow
1. Data loading and exploratory data analysis
- Load the dataset with pandas.
- Inspect sample records, dimensions, data types, and descriptive statistics.
- Check missing values and duplicate records.
- Explore numerical distributions and potential outliers using the IQR method, box plots, and KDE plots.
2. Train-test split
- Separate the predictors (X) from the target (y = Sales).
- Split the data into training and testing sets.
- Use an 80:20 train-test split with random_state=42.
3. Data preprocessing
- Impute numerical missing values using the training-set median.
- Impute categorical missing values using the training-set mode.
- Examine skewness and investigate transformations.
- Detect and cap numerical outliers using IQR bounds calculated from the training data.
- Encode categorical variables using one-hot encoding (get_dummies).
- Standardize numerical features using StandardScaler.
4. Exploratory analysis and statistical testing
- Examine numerical features against sales with regression plots.
- Compare sales across categorical groups using box plots.
- Review feature correlations with a heatmap.
- Apply one-way ANOVA to investigate whether average sales differ across categorical groups.
5. Linear Regression and model evaluation
- Train a LinearRegression model.
- Review model coefficients and intercept.
- Generate predictions for training and test data.
- Evaluate performance using:
  - R² score — proportion of target variation explained by the model.
  - RMSE — typical prediction error expressed in the target variable's units.
6. Regression diagnostics
The notebook investigates key assumptions and model diagnostics, including:
- Linearity
- Multicollinearity using correlation analysis and VIF
- Constant error variance using residual plots, White's test, and the Breusch–Pagan test
- Residual normality using a histogram, Q-Q plot, and Shapiro-Wilk test
- Error independence using ACF and the Durbin-Watson statistic
7. K-Nearest Neighbors comparison
A K-Nearest Neighbors Regressor is also fitted as an additional model for comparison.
Key Findings
The notebook's business interpretation reports the following findings:
- Conversion rate is identified as the strongest sales-related feature in the fitted model.
- Search Engine Marketing and Social Media spend have positive estimated relationships with sales; the notebook reports a stronger per-unit coefficient for Search than for Social Media and TV.
- Website traffic alone appears to have a comparatively small estimated relationship with sales after accounting for other included features.
- The notebook's written summary reports a test R² of approximately 0.95 and RMSE of approximately 6,400 for Linear Regression.
These figures are the results recorded in the notebook's interpretation. Re-run the notebook with the project dataset to verify the metrics in your environment.
Important: Regression coefficients describe associations in the data; they do not establish that a campaign change causes sales to increase. Validate business decisions with controlled experiments where possible.

How to Run the Project
1. Clone or download this repository.
2. Install the required libraries:
   pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels jupyter
3. Place market_sales - LMS.csv in the project folder, or update the CSV path in the notebook.
4. Open Jupyter Notebook:
   jupyter notebook
5. Open Linear Regression Project-Sales Prediction (2).ipynb.
6. Run the notebook cells from top to bottom.
Repository Structure
Market-Campaign-Sales-Prediction/
│
├── Linear Regression Project-Sales Prediction (2).ipynb
├── market_sales - LMS.csv                 # Add separately if sharing is permitted
└── README.md
Future Improvements
- Build a reusable scikit-learn preprocessing and modelling pipeline.
- Use cross-validation and hyperparameter tuning for a fairer model comparison.
- Compare Linear Regression with Ridge, Lasso, Random Forest, and other regression models.
- Add feature-importance and residual diagnostic visualizations.
- Export the final model and create a simple interface for sales predictions.
- Validate the model on new campaign data.
Skills Demonstrated
Python · Data Cleaning · Exploratory Data Analysis · Data Visualization · Feature Engineering · One-Hot Encoding · Standardization · Linear Regression · KNN Regression · Statistical Testing · Model Evaluation · Regression Diagnostics
Author
Yash Kumar
