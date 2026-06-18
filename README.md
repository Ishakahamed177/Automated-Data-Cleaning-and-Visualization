Data Cleaning & Reporting Automation using Titanic Dataset

Overview

This project automates the process of data cleaning, report generation, and visualization using the Titanic dataset. The workflow handles missing values, removes duplicate records, generates a detailed analytical report, and creates visual summaries automatically using Python.

Project Objective

The objective of this project is to automate data preprocessing and reporting workflows while gaining practical experience in data cleaning, visualization, and reporting automation.

Features

- Automated data cleaning and preprocessing
- Missing value detection and handling
- Duplicate record identification and removal
- Automated report generation
- Automated chart generation and visualization
- Export of cleaned dataset for further analysis

Dataset

Dataset: Titanic Dataset

The dataset contains passenger information including:

- Passenger ID
- Survival Status
- Passenger Class
- Name
- Gender
- Age
- Fare
- Ticket Details
- Cabin Information
- Embarkation Port

Data Cleaning Process

The following preprocessing steps were performed:

- Filled missing values in the Age column using the median value
- Filled missing values in the Embarked column using the mode value
- Replaced missing Cabin values with "Unknown"
- Removed duplicate records from the dataset

Generated Outputs

The project automatically generates the following files inside the output folder:

- Titanic_Cleaned.csv
- Titanic_Detailed_Report.txt
- Survival_Count.png
- Gender_Distribution.png
- Passenger_Class_Distribution.png
- Age_Distribution.png

Technologies Used

- Python
- Pandas
- Matplotlib

Project Structure

data-cleaning-reporting-automation-titanic/
│
├── train.csv
├── Titanic_Automation.py
│
└── output/
    ├── Titanic_Cleaned.csv
    ├── Titanic_Detailed_Report.txt
    ├── Survival_Count.png
    ├── Gender_Distribution.png
    ├── Passenger_Class_Distribution.png
    └── Age_Distribution.png

Installation

Install the required libraries:

pip install pandas matplotlib

How to Run

1. Download the Titanic dataset and place "train.csv" in the project folder.
2. Open the project in Python IDLE or any Python IDE.
3. Run the script:

python Titanic_Automation.py

4. The cleaned dataset, report, and visualizations will be automatically generated inside the "output" folder.

Learning Outcomes

Through this project, the following concepts were learned:

- Data preprocessing and cleaning
- Handling missing values
- Duplicate data removal
- Automated report generation
- Data visualization
- Workflow automation using Python

Conclusion

This project successfully demonstrates an automated data cleaning and reporting workflow using the Titanic dataset. By integrating preprocessing, reporting, and visualization into a single Python script, the project improves reporting efficiency and supports data-driven decision-making.
