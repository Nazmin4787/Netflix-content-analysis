Dataset Overview:

Netflix is one of the most popular media and video streaming platforms. They have over 8000 movies or tv shows available on their platform, as of mid-2021, they have over 200M Subscribers globally. 
The main goal of this project is to gain insights into the content distribution, explore trends, and understand the characteristics of the content on Netflix.

Key Features of the Dataset:

This tabular dataset consists of listings of all the movies and tv shows available on Netflix, along with details such as - cast, directors, ratings, release year, duration, etc.

Dataset Columns:

show_id: Unique identifier for each title
type: Type of content (Movie or TV Show)
title: Title of the content
director: Director(s) of the content (may contain multiple directors)
cast: Cast members (may contain multiple cast names)
country: Country of origin
date_added: Date when the content was added to Netflix
release_year: Year of release
rating: Content rating
duration: Duration of the content (for movies: in minutes, for TV shows: in seasons)
listed_in: Genre(s) of the content (may contain multiple genres)
description: Brief description of the content.

Data Cleaning & Preprocessing

The project includes:
Checking and handling missing values.
Replacing missing director, cast, and country values with "unknown".
Correcting misplaced rating values in the duration column.
Handling missing ratings using "NR".
Removing records with missing date_added.
Checking duplicate records.
Converting date_added into datetime format.
Creating year_added and month_added.

Objectives:

Analyze the distribution of Movies vs TV Shows.
Identify the most common Netflix genres.
Compare genre preferences between Movies and TV Shows.
Analyze country-wise content distribution.
Understand rating patterns across countries and content types.
Analyze how Netflix content additions changed over the years.
Study movie duration and TV Show seasons.
Generate business-oriented insights for Netflix.

Business Recommendations Based on the analysis:

Continue investing in popular genres such as Drama, International Movies, and Comedy.
Maintain a balanced mix of Movies and TV Shows.
Increase regional content based on country-specific preferences.
Maintain content for both mature and family audiences.
Consider producing more short TV Shows and limited-series content.
Extracting numerical duration and duration units.
Renaming listed_in to genre.

Tools & Technologies:

Python
Pandas
NumPy
Matplotlib
Seaborn
Jupyter Notebook



