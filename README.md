## Titanic Data Preprocessing Guide

This project demonstrates a basic preprocessing pipeline on the Titanic dataset.
It follows a structured approach to clean and prepare the data for machine learning tasks.

⸻

📌 Steps Covered

1. Import Dataset & Explore Basic Info
	•	Load the Titanic dataset using pandas.
	•	Explore:
	•	Shape of the dataset
	•	Data types of each column
	•	Missing values count

⸻

2. Handle Missing Values
	•	Fill missing Age values with the median.
	•	Fill missing Embarked values with the mode (most frequent value).
	•	Drop the Cabin column since it contains too many null values.

⸻

3. Encode Categorical Features
	•	Convert categorical columns (Sex, Embarked) into numerical values using Label Encoding.
	•	Sex: male → 1, female → 0
	•	Embarked: converted into integer codes

⸻

4. Normalize/Standardize Numerical Features
	•	Apply StandardScaler to scale Age and Fare.
	•	This ensures numerical features are standardized (mean = 0, std = 1).

⸻

5. Visualize & Remove Outliers
	•	Use boxplots to visualize outliers for Age and Fare.
	•	Apply the IQR method to remove extreme outliers.
	•	This reduces noise and improves model performance in later stages.
