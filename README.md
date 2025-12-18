Data Science Tasks: NumPy, Data Cleaning, and Visualization
This repository contains a set of tasks focusing on Python's core data science libraries: NumPy, Pandas, Matplotlib, and Seaborn.

Task 1: NumPy Fundamentals
In this task, we explore the core differences between NumPy arrays and Python lists, along with essential array operations.

Questions & Answers:
What is the main difference between a NumPy array and a standard Python list?

NumPy Arrays: Require all elements to be of the same type (homogeneous). They are stored in contiguous memory locations, making them much faster for numerical computations.


Python Lists: Can contain different data types (heterogeneous) and are less efficient for large-scale mathematical operations.

How do you access the element in the second row and third column of a 2D NumPy array?

Using the syntax: arr[1, 2].

What is the purpose of the axis parameter?

The axis parameter defines the dimension along which a function (like sum) is applied.


axis=0: Operates along the columns (vertical sum).


axis=1: Operates along the rows (horizontal sum).


Example: For arr = [[1, 2], [3, 4]], np.sum(arr, axis=0) results in [4, 6], while np.sum(arr, axis=1) results in [3, 7].

* vs @ Operators:


*: Performs element-wise multiplication (both arrays must have the same shape).


@: Performs standard matrix multiplication (dot product), requiring the number of columns in the first matrix to equal the number of rows in the second.

🍬 Task 2: Data Cleaning (Candy Hierarchy 2017)
The goal was to clean a messy survey dataset regarding candy preferences.

Dataset: candyhierarchy2017.xlsx
Steps Performed:

Exploration: Checked for duplicates and handled missing values (NaNs).


Column Management: Dropped columns with excessive missing data and renamed others for consistency.

Imputation Strategies:


Going Out / Gender: Filled missing values using the Mode.


Age: Filled missing values using the Mean.

Visualizations:

Analyzed the age distribution post-cleaning.

Identified and visualized the Top 10 "Loved" and "Hated" candies based on survey responses.

📊 Task 3: Data Visualization (Loan Approval)
Analysis of applicant demographics and loan characteristics to understand approval patterns.

Dataset: Loan Approval Dataset
Insights & Analysis:
Income & Age:

Most applicants fall within a specific lower-to-middle income range.

Analyzed income variability, specifically comparing older applicants (60+) to younger ones.

Identified income disparities between approved and rejected applicants across age groups.

Loan Purpose:

Determined the most frequent loan purposes (e.g., Education, Medical, Venture).

Identified which purposes have the highest approval and rejection rates.

Home Ownership:

Found that Mortgage or Rent categories are often most common among applicants.

Explored the correlation between owning a home with a mortgage and approval likelihood.

🛠️ Tools Used
Python

NumPy for numerical operations.

Pandas for data manipulation and cleaning.

Matplotlib & Seaborn for data visualization.
