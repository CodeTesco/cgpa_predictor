Objective
Built an automated machine learning pipeline to predict a student's final CGPA based strictly on their total study hours.

Engineering Pipeline
Constructed a Scikit-Learn ColumnTransformer pipeline to handle data preprocessing securely.
Handled missing data via SimpleImputer (mean strategy).
Normalized numerical features using StandardScaler.
Deployed a Simple LinearRegression (Ordinary Least Squares) model.

Performance & Results
Test Metric: Achieved an R2 score of 0.81.The model successfully explains 81% of the variance in CGPA using only a single predictor variable.

Data Diagnosis
While the pipeline is mathematically sound and functions perfectly, visual exploratory data analysis (scatter matrices) and the unnaturally high $R^2$ score for a human behavioral metric indicate the dataset is synthetic.

Conclusion
The regression architecture is fully functional, properly handles single-variable inputs, and successfully exports clean predictions via Pandas. The pipeline is structurally sound and ready to be repurposed for organic, multi-variable real-world datasets.