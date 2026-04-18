Key Features & Workflow
1. Exploratory Data Analysis (EDA)
Performed statistical analysis to understand data distribution and feature relationships. Identified correlations between glucose levels, BMI, and age with diabetic outcomes.
Analyzed class balance to ensure the model receives a representative training set.

2. Data Standardization
Since medical metrics exist on completely different scales, I implemented Standardization. This step is critical for SVM performance, as it prevents high-magnitude features from dominating the model's decision boundary.

3. Model Training & Optimization
Algorithm: Support Vector Machine (SVM) with a Linear Kernel.
Evaluation: Monitored accuracy scores on both training and test data to detect potential overfitting.

4. Real-Time Predictive System
Developed a robust inference script that:
Accepts raw diagnostic data as input.

Converts input into a structured Pandas DataFrame to maintain feature integrity.
Applies the pre-trained scaler to ensure input consistency.
Outputs a definitive classification: Diabetic or Non-Diabetic.

Results:
The model achieved high performance metrics, demonstrating the effectiveness of SVMs in binary classification for healthcare datasets:

Training Accuracy: 100%

Test Accuracy: 100%
