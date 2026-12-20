# Netflix_eda_analysis
Exploratory data analysis of Netflix movies and TV shows using Python.

# Netflix EDA Analysis 🎬

## Overview
An Exploratory Data Analysis (EDA) of Netflix titles to understand content distribution, addition trends, genres, production countries, and content duration.

## Dataset
- Dataset: Netflix Movies and TV Shows.
- Original dataset: 8,807 rows and 12 columns.
- Final dataset after cleaning: 8,797 rows.
- Time coverage: 2008–2021 (based on the available records).
- Source: [Netflix Dataset – Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

## Data Cleaning
The following cleaning steps were performed:

- Handled missing values in columns such as director, cast, country, and other relevant fields.
- Identified and corrected 3 misplaced duration values in the `rating` column.
- Converted columns such as `date_added` into appropriate datetime formats and handled data types.
- Removed 10 invalid or incomplete records during the cleaning process.
- Identified 450 potential outliers in movie duration using the IQR method. These were retained because they could represent genuine movie durations.

## Key Insights

1. **Movies vs TV Shows:** Movies account for approximately 69.7% (6,131 titles), while TV Shows account for 30.3% (2,666 titles), making the Netflix content movie-heavy.

2. **Content Addition Trends:** July (827), December (813), and September (770) had the highest content additions. Friday was the most common day for content additions, with 2,498 titles.

3. **Genre Distribution:** International Movies (2,752), Dramas (2,427), and Comedies (1,674) were the top three genres.

4. **Production Countries:** The United States leads with 3,684 titles, followed by India (1,046) and the United Kingdom (805).

5. **Content Duration:** Movies typically have a duration of 90–100 minutes, with a mean of 99.6 minutes and median of 98 minutes. Most TV Shows have only one season.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Screenshots

### 1. Movies vs TV Shows
![Content Distribution](screenshots/content_distribution.png)

### 2. Content Addition Trends
![Content Additions](screenshots/content_added_Each_year.png)

### 3. Top Netflix Genres
![Top Genres](screenshots/top10_genres.png)

### 3. Top Content Producing Countries
![Top Genres](screenshots/top10_countries.png)

## Limitations

- Missing director (2,634), cast (825), and country (831) values limit some analyses.
- The dataset only covers information available up to september 2021.
- The analysis describes content availability and addition patterns, not actual audience preferences or viewing behaviour.

## Conclusion

This project helped explore Netflix's content catalogue through data cleaning, visualization, and exploratory data analysis. It highlights content distribution, addition trends, popular genres, production countries, and movie and TV Show durations.
