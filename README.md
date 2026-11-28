# Exploratory Data Analysis and Visualization of the Netflix Library

## Project Overview

This project explores the Netflix Movies and TV Shows dataset using Exploratory Data Analysis (EDA) and data visualization techniques. The goal is to identify patterns, trends, and differences in Netflix's content library by examining various characteristics of movies and TV shows.

Using Python, the dataset was cleaned, analyzed, and visualized to explore content distribution, movie runtimes, release years, genres, and trends in content added to Netflix.

## Dataset

The project uses the Netflix Movies and TV Shows dataset obtained from Kaggle.

- **Dataset size:** 8,807 records
- **Number of variables:** 12 original variables
- **Content types:** Movies and TV Shows
- **Format:** CSV

The dataset includes information such as title, director, cast, country, date added, release year, rating, duration, and genres.

## Objectives

- Explore and clean the Netflix dataset.
- Analyze the distribution of movies and TV shows.
- Examine trends in content release years and content additions.
- Explore movie runtimes across different ratings.
- Identify the most common genres.
- Investigate relationships between different variables.
- Present findings using appropriate data visualization techniques.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Data Cleaning and Preprocessing

The following preprocessing steps were performed:

- Checked for duplicate records.
- Examined missing values.
- Replaced missing values in director, cast, and country columns with "Unknown".
- Removed rows with missing rating, date_added, and duration values.
- Converted date_added into a datetime format.
- Extracted the year content was added to Netflix.
- Converted movie duration into a numerical variable for analysis.

## Analytical Questions and Visualizations

The project explores 10 analytical questions using different visualization techniques.

| No. | Analytical Question | Visualization |
|---|---|---|
| 1 | How are movie runtimes distributed on Netflix? | Histogram |
| 2 | What is the distribution of the original release years of content? | Density Plot |
| 3 | What percentage of content consists of Movies versus TV Shows? | Count Plot |
| 4 | What are the most common primary genres on Netflix? | Horizontal Bar Chart |
| 5 | How do movie runtimes compare across age ratings? | Box Plot |
| 6 | How does the release year distribution differ between Movies and TV Shows? | Violin Plot |
| 7 | Is there a relationship between a movie's original release year and how long it is? | Scatter Plot |
| 8 | Is there a relationship between the month content is added and content type? | Heatmap |
| 9 | How has content added to Netflix changed over time? | Line Chart |
| 10 | What proportion of Netflix's library consists of modern content versus older catalog content? | Donut Chart |

## Key Findings

- Movies make up a larger portion of the Netflix library than TV Shows.
- Dramas and Comedies are among the most common primary genres.
- Most movie runtimes are concentrated around approximately 90 to 110 minutes.
- The Netflix library contains a larger proportion of content released in more recent years.
- Content additions increased considerably during the late 2010s.
- The dataset shows differences in release-year distributions between Movies and TV Shows.
- The analysis explores the distribution of movie runtimes across different maturity ratings.

## Overall Conclusion

Through this project, exploratory data analysis and visualization techniques were used to examine the Netflix Movies and TV Shows dataset and identify patterns in its content library.

The analysis highlighted differences between movies and TV shows, explored movie runtimes and genres, and examined trends in content release years and content additions. Using different types of visualizations helped present the dataset in a clearer and more understandable way.

This project provided practical experience in data cleaning, exploratory data analysis, selecting appropriate visualization techniques, and interpreting data-driven findings using Python.

## References

Bansal, S. (2021). *Netflix Movies and TV Shows: Listings of movies and TV shows on Netflix*. Kaggle.

## Visualisation of Analysis

#### Distribution of content release 
<img src="Screenshot 2026-11-28 at 17.00.27.png" width="700">

#### Library Release Era
<img src="Screenshot 2026-11-28 at 17.01.12.png" width="700">

#### Movie Runtime and Release Year
<img src="Screenshot 2026-11-28 at 17.00.55.png" width="700">

#### Content Added Year_Over_Year
<img src="Screenshot 2026-11-28 at 17.01.27.png" width="700">

#### Common Genres 
<img src="Screenshot 2026-11-28 at 17.03.50.png" width="700">

