Movie Data Analysis | Exploratory Data Analysis using Python

Project Overview

This project explores a movie dataset to uncover insights into the film industry through data cleaning, manipulation, and exploratory data analysis (EDA).

The analysis focuses on movie profitability, IMDb ratings, director performance, genre combinations, and the relationship between audience and critic reviews.

The objective is to identify patterns and trends in movie performance using Python and its data analysis libraries.

Objectives

- Analyse movie budgets, gross collections, and profitability.
- Identify the top 10 highest-profit movies.
- Extract the IMDb Top 250 movies based on ratings and minimum voting criteria.
- Identify directors with the highest average IMDb ratings.
- Analyse movie genre combinations based on average gross collections.
- Compare critic and audience reviews for selected actors.

Tools & Technologies

- Python – Data analysis and manipulation
- Pandas – Data cleaning, transformation, grouping, and analysis
- NumPy – Numerical operations and handling missing values
- Jupyter Notebook – Interactive analysis and documentation

Key Analysis Performed

1. Data Cleaning and Preprocessing

- Inspected dataset structure, columns, data types, and missing values.
- Removed irrelevant columns to focus on the analysis objectives.
- Handled missing values and removed records with incomplete financial information.
- Checked data retention after cleaning.

2. Movie Profitability Analysis

- Converted movie budgets and gross collections into million-dollar units.
- Calculated movie profit by subtracting budget from gross collection.
- Identified the 10 movies with the highest profits.
- Removed duplicate records before finalising the results.

3. IMDb Top 250 Analysis

- Identified the top 250 movies based on IMDb ratings.
- Applied a minimum threshold of 25,000 user votes.
- Assigned ranks to the selected movies.
- Extracted non-English movies from the resulting list.

4. Director Performance Analysis

- Grouped movies by director.
- Calculated average IMDb ratings.
- Identified the 10 directors with the highest average ratings.

5. Genre Analysis

- Extracted the first two genres associated with each movie.
- Grouped movies by genre combinations.
- Identified the five combinations with the highest average gross collections.

6. Critic vs Audience Review Analysis

- Analysed movies featuring Meryl Streep, Leonardo DiCaprio, and Brad Pitt as the first-listed actor.
- Compared average critic reviews and audience reviews.
- Examined differences in critic and audience engagement across the selected actors.

Key Learnings

- Gained practical experience in cleaning and preprocessing real-world datasets.
- Applied filtering, sorting, grouping, aggregation, and data transformation techniques using Pandas.
- Developed an understanding of profitability and rating-based movie analysis.
- Explored how financial performance, genres, directors, and reviews can be analysed to identify trends.

How to Run the Project

1. Clone or download this repository.

2. Install the required libraries:
   
   pip install pandas numpy jupyter

3. Place the movie dataset in the project directory.

4. Update the dataset file path in the notebook to match its location.

5. Open and run the notebook:
   
   jupyter notebook

6. Run the notebook cells sequentially to reproduce the analysis.

Project Files

- "Movie_Data_Analysis.ipynb" – Jupyter Notebook containing the complete analysis.
- "README.md" – Project documentation.

Dataset

The project uses a movie dataset containing information about movie titles, budgets, gross collections, IMDb ratings, genres, directors, actors, and reviews.

The dataset is not included in this repository. Please ensure that you have access to the original dataset before running the notebook.
