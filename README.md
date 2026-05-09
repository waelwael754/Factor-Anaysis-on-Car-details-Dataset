Factor Analysis on Car Market Dataset

Project Overview:
This project performs Factor Analysis (FA) to identify underlying latent variables that influence car characteristics and market pricing. The goal is to reduce the dimensionality of the dataset by grouping related features—like horsepower, engine size, and price—into broader factors for better interpretation.

Key Steps Taken:

Data Cleaning: Handled missing values and removed outliers using the IQR (Interquartile Range) method.

Pre-processing: Scaled the data and checked for multicollinearity.

Factorability Tests: Performed KMO (Kaiser-Meyer-Olkin) and Bartlett’s Test to ensure the data is suitable for Factor Analysis.

Factor Extraction: Used Eigenvalues and Scree Plots to determine the optimal number of factors.

Rotation: Applied Varimax Rotation to make the factors easier to interpret.

Technologies Used:

Python

Pandas & NumPy

Matplotlib & Seaborn

Factor-Analyzer

Scikit-learn

Dataset Details:
The analysis was performed on a car market dataset containing features such as vehicle dimensions, engine performance (Horsepower, RPM), fuel efficiency, and pricing details.

How to Run:

Clone the repository.

Install dependencies: pip install pandas matplotlib seaborn factor_analyzer scikit-learn.

Execute the script or notebook to view results and factor loadings.
