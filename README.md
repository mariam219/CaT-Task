# Data Science Portfolio: NumPy and Data Analysis Projects

This repository contains a set of programming and analytical tasks covering the fundamentals of NumPy, data cleaning processes, and data visualization.

---

## Tasks and Projects

### 1. NumPy Fundamentals
In this task, I focused on understanding the core differences and mathematical operations in the NumPy library.

* **Difference between NumPy Array and Python List:** I identified that NumPy arrays are homogeneous and stored in contiguous memory, which makes them significantly faster for numerical computations compared to standard Python lists.
* **Accessing Elements:** I used the syntax `arr[1, 2]` to access the element in the second row and third column of a 2D array.
* **Axis Parameter:** I demonstrated the use of the axis parameter where `axis=0` applies the operation column-wise and `axis=1` applies it row-wise.
* **Multiplication Operators:** I distinguished between `*` for element-wise multiplication and `@` for formal matrix multiplication (dot product).

---

### 2. Data Cleaning
**Dataset:** `candyhierarchy2017.xlsx`

I performed a comprehensive cleaning process on a candy survey dataset, which included the following steps:
* Explored the data and identified the basic structure.
* Handled missing values (NaNs) and duplicates.
* Dropped columns with a high percentage of missing data.
* Renamed columns to follow a proper and consistent naming style.
* **Handling Missing Values:**
    * I imputed missing values in the **Age** column using the **Mean**.
    * I imputed missing values in the **Gender** and **Going Out** columns using the **Mode**.
* **Visual Results:** I displayed the age distribution after cleaning and identified the top 10 most loved and hated candies.

---

### 3. Data Visualization
**Dataset:** `Loan Approval Dataset`

I analyzed applicant data to answer key business questions regarding loan approvals:
* **Income and Age:** I identified the most common income ranges for applicants and analyzed income variability among older applicants (age 60+).
* **Loan Status:** I compared income differences between approved and rejected applicants across various age groups.
* **Loan Purpose:** I identified the most frequent loan purposes and determined which categories had the highest approval and rejection rates.
* **Home Ownership:** I analyzed the relationship between home ownership categories (Mortgage, Rent, Own) and the likelihood of loan approval.

---

## Tech Stack
| Library | Usage |
| :--- | :--- |
| **NumPy** | Numerical operations and array manipulation |
| **Pandas** | Data manipulation and cleaning |
| **Matplotlib** | Basic data visualization |
| **Seaborn** | Advanced statistical visualization |

---

## Visuals
(Relevant plots and charts from the notebooks can be inserted here)

---
**Author:** [Your Name]
