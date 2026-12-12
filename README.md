# Exploratory Data Analysis on Student Academic Data

An exploratory data analysis (EDA) project using Python to examine
student profiles, academic performance, educational background, and
related factors. The analysis uses Pandas, NumPy, Matplotlib, and
Seaborn to answer data-driven questions about CGPA, graduation year,
Python experience, family income, college, city, and course
participation.

## Project Overview

This project explores a student-related dataset containing **4,894
records and 16 columns**. The notebook investigates the dataset through
data inspection, summary statistics, grouping, visualization-oriented
Python libraries, and analytical questions.

The analysis focuses on understanding patterns in students' academic
results and background information. It also examines whether selected
attributes, such as family income, are associated with CGPA.

## Objectives

-   Understand the structure and contents of the student dataset.
-   Examine unique student email IDs and the distribution of graduation
    years.
-   Calculate the average CGPA and compare CGPA across colleges and
    cities.
-   Explore students' experience with Python programming.
-   Estimate average family income from income-range categories.
-   Detect potential outliers in the `Quantity` attribute using the IQR
    method.
-   Explore the correlation between encoded family-income categories and
    CGPA.

## Dataset

The analysis uses `data.xlsx`, which contains the worksheet
`All Events Data`.

-   **Records:** 4,894
-   **Columns:** 16

### Main attributes

  -----------------------------------------------------------------------
  Attribute                           Description
  ----------------------------------- -----------------------------------
  `First Name`                        Student/attendee first name

  `Email ID`                          Email identifier used to count
                                      unique IDs

  `Quantity`                          Number of courses completed /
                                      quantity field used in the
                                      notebook's outlier analysis

  `Events`                            Event name

  `Attendee Status`                   Attendance status

  `College Name`                      College or institution name

  `Designation`                       Participant designation

  `Year of Graduation`                Graduation year

  `City`                              City associated with the
                                      participant

  `CGPA`                              Student's cumulative grade point
                                      average

  `Experience with python (Months)`   Reported Python experience in
                                      months

  `Family Income`                     Family-income range

  `Expected salary (Lac)`             Expected salary in lakh

  `Leadership- skills`                Leadership-skills response
  -----------------------------------------------------------------------

The worksheet also contains event-discovery fields, including how
participants learned about an event and an optional free-text response.

## Tools & Libraries

-   **Python** -- analysis and data manipulation
-   **Pandas** -- loading, inspecting, grouping, and transforming
    tabular data
-   **NumPy** -- numerical operations and handling missing values
-   **Matplotlib** -- plotting and visualization
-   **Seaborn** -- statistical and categorical visualizations
-   **Jupyter Notebook** -- interactive analysis environment
-   **Excel (`.xlsx`)** -- dataset format

## Analysis Workflow

### 1. Data loading and inspection

-   Imported the required Python libraries.
-   Loaded the Excel worksheet into a Pandas DataFrame.
-   Inspected the DataFrame structure and column information using
    `data.info()`.

### 2. Academic and student-profile analysis

The notebook addresses the following questions:

1.  How many unique students are included in the dataset, based on
    unique `Email ID` values?
2.  What is the average student CGPA?
3.  How are students distributed across graduation years?
4.  How is students' Python programming experience distributed?
5.  What is the average family income, estimated using the midpoint of
    each income range?
6.  Which five colleges have the highest average CGPA?
7.  Are there outliers in the `Quantity` attribute, using the 1.5 × IQR
    rule?
8.  What is the average CGPA for students from each city?
9.  Is there a measurable correlation between encoded family-income
    categories and CGPA?

### 3. Analytical methods used

-   Descriptive statistics and DataFrame inspection
-   `nunique()` and `value_counts()`
-   `groupby()` with `mean()`
-   Sorting and selecting top results
-   Income-range conversion using category midpoints
-   Outlier detection using the Interquartile Range (IQR)
-   Category encoding and correlation analysis

## How to Run the Project

1.  Clone this repository:

    ``` bash
    git clone <your-repository-url>
    cd <your-repository-folder>
    ```

2.  Install the required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn openpyxl jupyter
    ```

3.  Keep `data.xlsx` in the same directory as the notebook.

4.  Launch Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

5.  Open `EDA on Student_s Academic Performance.ipynb` and run the cells
    in order.

## Important Notes & Limitations

-   The notebook counts unique `Email ID` values as unique students;
    this assumes each student is represented by a consistent email
    address.
-   Average family income is estimated from the midpoint of the income
    ranges. The `7 Lakh+` category does not have an upper bound, so the
    current midpoint-conversion function returns a missing value for
    that category. The reported average therefore excludes those rows.
-   The family-income correlation uses ordinal numeric labels for income
    ranges. This is an exploratory encoding, not a precise measurement
    of household income, and correlation does not establish causation.
-   The notebook examines `Quantity` for outliers. The dataset column is
    named `Quantity`; its interpretation should be verified against the
    dataset documentation before drawing conclusions about courses
    completed.
-   The notebook's questions and code are the basis of this README.
    Visualizations or conclusions not present in the notebook have not
    been assumed.

## Repository Structure

``` text
.
├── EDA on Student_s Academic Performance.ipynb
├── data.xlsx
└── README.md
```

## What I Learned

This project provided hands-on practice in loading and inspecting Excel
data, manipulating DataFrames, grouping and aggregating records,
handling categorical ranges, detecting outliers with IQR, and exploring
relationships between student attributes and CGPA using Python.

## Author

**AISHWARYA SRIGADHA**

------------------------------------------------------------------------

If you have suggestions or feedback, feel free to open an issue or
contribute.
