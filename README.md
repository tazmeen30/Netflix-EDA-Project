# Netflix Movies and TV Shows — Exploratory Data Analysis

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Netflix Movies and TV Shows dataset to identify patterns, trends, content distribution and relationships between selected variables.

This project was completed as part of the AI & Machine Learning Internship Program at Pluto Academy.

## Project Objectives

- Understand the structure and characteristics of the dataset.
- Identify and handle missing and inconsistent values.
- Analyse content distribution, production countries, catalogue additions, ratings and genres.
- Explore movie duration distribution and correlations.
- Generate meaningful, data-backed insights through visualizations.

## Dataset

- Source: Kaggle
- Dataset: Netflix Movies and TV Shows
- Total Records: 8,807
- Original Columns: 12
- Movies: 6,131
- TV Shows: 2,676

Dataset Link:
https://www.kaggle.com/datasets/shivamb/netflix-shows

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

## Project Methodology

### 1. Data Loading and Inspection

- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Examined dataset dimensions, column names and data types.
- Identified missing values and duplicate records.

### 2. Data Cleaning

- Replaced missing categorical values with "Unknown".
- Converted the date_added column into datetime format.
- Checked for duplicate records.
- Corrected three movie durations incorrectly stored in the rating column.
- Retained extreme movie durations due to insufficient evidence of data errors.

### 3. Feature Engineering

Created additional columns for analysis:

- year_added
- month_added
- duration_minutes (for movies)

### 4. Exploratory Data Analysis

The following analytical questions were explored:

1. What is the distribution of movies and TV shows?
2. Which countries are most represented in the catalogue?
3. How have catalogue additions changed over the years?
4. What are the most common content ratings?
5. What are the top 10 content categories?

### 5. Data Visualization

Six distinct visualization types were implemented:

| Visualization | Purpose |
| --- | --- |
| Pie Chart | Movies and TV shows distribution |
| Bar Chart | Countries, ratings and genres |
| Line Chart | Yearly catalogue additions |
| Histogram | Movie duration distribution |
| Scatter Plot | Release year vs. movie duration |
| Heatmap | Correlation between numerical features |

## Key Findings

1. Movies account for 69.62% of the catalogue, while TV shows account for 30.38%.

2. The United States is the most represented production country, with 3,690 titles, followed by India with 1,046 titles.

3. The year 2019 recorded the highest number of catalogue additions, with 2,016 titles.

4. TV-MA is the most common content rating, with 3,207 titles, followed by TV-14 with 2,160 titles.

5. International Movies is the most frequently represented content category, with 2,752 titles, followed by Dramas and Comedies.

## Additional Statistical Findings

- Average movie duration: 99.56 minutes
- Median movie duration: 98 minutes
- Minimum movie duration: 3 minutes
- Maximum movie duration: 312 minutes
- Standard deviation: 28.29 minutes
- Skewness: 0.2034
- Release year and duration correlation: -0.2063

The correlation analysis indicates weak linear relationships among the selected numerical features.

## Most Surprising Finding

Three movie durations were incorrectly stored in the content rating column. This issue was discovered during exploratory analysis and corrected without deleting any records.

This finding demonstrated the importance of continuous data validation throughout the analytical process.

## Project Files

- Netflix_Movies_TV_Shows_EDA.ipynb
- README.md

## How to Run the Project

1. Download the dataset from the Kaggle link provided above.
2. Open the project notebook in Google Colab.
3. Upload the netflix_titles.csv file.
4. Select Runtime and then Run all.
5. Explore the analytical outputs and visualizations.

## Google Colab Notebook

[Open Notebook in Google Colab](https://colab.research.google.com/drive/1TxZIlib2UBP5izuveHZ-aq3g1KeDOT7H?usp=sharing)

## Limitations

- The dataset represents historical Netflix catalogue information.
- The latest recorded addition date is September 25, 2021.
- Ten records have missing addition dates.
- Titles may belong to multiple countries and content categories.
- The dataset does not contain viewership or audience preference information.

## Conclusion

This project demonstrates the application of data cleaning, feature engineering, exploratory data analysis, descriptive statistics and data visualization to extract meaningful insights from a real-world dataset.

## Author

Tazmeen

Computer Science and Engineering Graduate

Aspiring Data Analyst
