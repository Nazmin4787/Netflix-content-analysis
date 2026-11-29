# What's actually on Netflix? An exploratory look at the catalog

I wanted to know what Netflix's library really looks like: how much of it is movies versus shows, which genres pile up, how different countries compare, and how the catalog grew. This repo is the notebook I used to find out, plus the charts that ended up mattering.

One thing to keep in mind from the start: the data lists what Netflix *has*, not what people *watch*. Everything below is about catalog size and mix. It says nothing about viewership.

## The data

`netflix_data.csv` has 8,807 titles and 11 columns: type, title, director, cast, country, date added, release year, rating, duration, genres and a short description.

It needed some cleaning before it was usable:

- **Director, cast and country** were blank for 30%, 9% and 9% of titles. I filled those with `unknown` rather than dropping rows, since the other columns were fine.
- **Three Louis C.K. specials** had their running time typed into the rating column (`74 min`, `84 min`, `66 min`) and nothing in duration. I moved the values to the right column.
- **Seven titles** ended up with no rating at all, so they went into `NR` (not rated).
- **Ten titles** had no date added. A date isn't something you can sensibly guess, so I dropped them.
- I split `duration` into a number and a unit, pulled the year and month out of `date_added`, and renamed `listed_in` to `genre`.

No duplicates turned up. After cleaning there are **8,797 titles**: 6,131 movies (69.7%) and 2,666 TV shows (30.3%).

## What I found

### Movies outnumber shows in every big market

![Movies vs TV shows in the top five countries](images/01_movies_vs_tv_by_country.png)

Movies are roughly seven in ten titles overall, and that holds up country by country. The US has by far the most of both (2,751 movies, 932 shows). India is the odd one out: 962 movies against only 84 shows, so about 92% of its titles are films. The UK is the most balanced of the five at roughly two movies for every show.

### Drama and international titles dominate the genre list

![Top 10 genres](images/02_top_genres.png)

International Movies (2,752) and Dramas (2,427) sit well ahead of everything else, with Comedies third at 1,674. Dramas have about four times as many titles as Romantic Movies. Titles carry more than one genre tag, so these counts overlap and won't add up to the catalog size.

### Genre taste changes a lot from country to country

![Genre share by country](images/03_genre_share_by_country.png)

Each column is one country and shows how its titles split across the ten biggest genres. A few things jump out:

- International TV Shows are almost half of South Korea's list (47.2%) and 40.7% of Japan's.
- India leans on International Movies (36.1%) and Dramas (27.7%). France looks similar at 28.9% and 23.3%.
- The US is the opposite. International Movies are only 4.2% there, and its mix is spread across Dramas, Comedies and Documentaries.

### The catalog grew fast, then eased off

![Titles added per year](images/04_titles_added_per_year.png)

Hardly anything was added before 2015. After that, additions climbed every year and peaked at around 2,000 titles in 2019, then slid to roughly 1,500 by 2021. I'd be careful reading that drop as a real slowdown, because the data doesn't cover all of 2021.

### Shows skew a bit more mature than movies

![Ratings by content type](images/05_ratings_by_type.png)

In raw counts movies win almost every rating, which is just because there are more of them. Compare shares instead and the picture flips slightly: TV-MA is about 43% of all TV shows but about 34% of movies. R, PG-13 and PG are movie-only ratings in practice. The family ratings (TV-Y and TV-Y7) are the places where shows beat movies.

### India's catalog is rated differently

![Ratings by country](images/06_ratings_by_country.png)

TV-MA is the biggest slice in the US, UK and Canada (24% to 31%), and R-rated titles make up around 18% in each. India doesn't follow that pattern: 54.7% of its titles are TV-14 and almost none are R.

### Most movies run 90 to 110 minutes, most shows get one season

![Duration of movies and shows](images/07_duration.png)

The average movie is 99.6 minutes. For TV, 1,793 of the 2,666 shows (about 67%) have a single season, and the count drops quickly after that.

## What this suggests

Take these as reasonable readings of the data, not firm conclusions, since there's no viewing data behind them.

- Drama, comedy and international titles are where the catalog is heaviest, so that's where Netflix has clearly invested.
- Regional taste is real. Korea and Japan lean toward shows, India toward movies, and the US toward a wider mix, so one global mix wouldn't fit everyone.
- A big share of shows are single-season, which fits a limited-series approach.
- Mature ratings (TV-MA, TV-14) carry most of the catalog, with a smaller family section alongside.

## Things to know before trusting the charts

- **"unknown" shows up as a country.** In the two heatmaps it takes one of the top-10 (and top-5) slots, so the "top 5 countries" rating chart is really four countries plus the unknown bucket. I'd filter it out in a next pass.
- **Multi-country and multi-genre titles are counted once per country or genre**, which is why some totals exceed the number of titles.
- **2021 is incomplete**, so the last point on the growth chart is a partial year.
- **Release year versus date added** are different things. Many older titles were added to Netflix years after they came out.


## Data Cleaning & Preprocessing

The project includes:
Checking and handling missing values.
Replacing missing director, cast, and country values with "unknown".
Correcting misplaced rating values in the duration column.
Handling missing ratings using "NR".
Removing records with missing date_added.
Checking duplicate records.
Converting date_added into datetime format.
Creating year_added and month_added.

## Objectives:

Analyze the distribution of Movies vs TV Shows.
Identify the most common Netflix genres.
Compare genre preferences between Movies and TV Shows.
Analyze country-wise content distribution.
Understand rating patterns across countries and content types.
Analyze how Netflix content additions changed over the years.
Study movie duration and TV Show seasons.
Generate business-oriented insights for Netflix.

## Business Recommendations Based on the analysis:

Continue investing in popular genres such as Drama, International Movies, and Comedy.
Maintain a balanced mix of Movies and TV Shows.
Increase regional content based on country-specific preferences.
Maintain content for both mature and family audiences.
Consider producing more short TV Shows and limited-series content.
Extracting numerical duration and duration units.
Renaming listed_in to genre.

## Tools & Technologies:

Python
Pandas
NumPy
Matplotlib
Seaborn
Jupyter Notebook
## Files

```
.
├── netflix_analysis_final.ipynb   # cleaning, charts and write-up
├── netflix_data.csv               # raw data (add this yourself)
├── images/                        # charts used in this README
└── README.md
```



