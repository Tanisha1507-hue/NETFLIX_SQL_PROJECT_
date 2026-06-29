# 🎬 Netflix Content Analysis — SQL Project

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Analytics-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

A structured SQL project analyzing Netflix's movies and TV shows dataset to uncover content trends, audience insights, and regional distribution patterns built and executed in **pgAdmin 4**.


## Project Overview

This project dives into Netflix's content library using PostgreSQL. Through 15 business-driven queries, it explores content type distribution, ratings, genres, directors, actors, and keyword-based categorization to simulate the kind of analysis a data analyst might perform for a streaming platform.

---

## Dataset

- **Source:** [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- **Tool Used:** pgAdmin 4 (PostgreSQL)
- **Rows:** ~8,800+ titles

---

##  Schema

```sql
DROP TABLE IF EXISTS netflix;

CREATE TABLE netflix (
    show_id      VARCHAR(5),
    type         VARCHAR(10),
    title        VARCHAR(250),
    director     VARCHAR(550),
    casts        VARCHAR(1050),
    country      VARCHAR(550),
    date_added   VARCHAR(55),
    release_year INT,
    rating       VARCHAR(15),
    duration     VARCHAR(15),
    listed_in    VARCHAR(250),
    description  VARCHAR(550)
);


##  Objectives

- Analyze the split between Movies and TV Shows
- Identify the most common content ratings per type
- Explore release trends by year and country
- Categorize content using keyword-based logic
- Surface top actors, directors, and genres

---

## Business Questions & SQL Solutions

### 1. Count of Movies vs TV Shows
```sql
SELECT type, COUNT(*)
FROM netflix
GROUP BY 1;
```

---

### 2. Most Common Rating per Content Type
```sql
WITH RatingCounts AS (
    SELECT type, rating, COUNT(*) AS rating_count
    FROM netflix
    GROUP BY type, rating
),
RankedRatings AS (
    SELECT type, rating, rating_count,
           RANK() OVER (PARTITION BY type ORDER BY rating_count DESC) AS rank
    FROM RatingCounts
)
SELECT type, rating AS most_frequent_rating
FROM RankedRatings
WHERE rank = 1;
```

---

### 3. All Movies Released in a Specific Year (e.g., 2020)
```sql
SELECT *
FROM netflix
WHERE release_year = 2020;
```

---

### 4. Top 5 Countries by Content Volume
```sql
SELECT *
FROM (
    SELECT UNNEST(STRING_TO_ARRAY(country, ',')) AS country,
           COUNT(*) AS total_content
    FROM netflix
    GROUP BY 1
) AS t1
WHERE country IS NOT NULL
ORDER BY total_content DESC
LIMIT 5;
```

---

### 5. Longest Movie on Netflix
```sql
SELECT *
FROM netflix
WHERE type = 'Movie'
ORDER BY SPLIT_PART(duration, ' ', 1)::INT DESC;
```

---

### 6. Content Added in the Last 5 Years
```sql
SELECT *
FROM netflix
WHERE TO_DATE(date_added, 'Month DD, YYYY') >= CURRENT_DATE - INTERVAL '5 years';
```

---

### 7. All Content by Director 'Rajiv Chilaka'
```sql
SELECT *
FROM (
    SELECT *, UNNEST(STRING_TO_ARRAY(director, ',')) AS director_name
    FROM netflix
) AS t
WHERE director_name = 'Rajiv Chilaka';
```

---

### 8. TV Shows with More Than 5 Seasons
```sql
SELECT *
FROM netflix
WHERE type = 'TV Show'
  AND SPLIT_PART(duration, ' ', 1)::INT > 5;
```

---

### 9. Content Count by Genre
```sql
SELECT UNNEST(STRING_TO_ARRAY(listed_in, ',')) AS genre,
       COUNT(*) AS total_content
FROM netflix
GROUP BY 1;
```

---

### 10. Top 5 Years by Average Content Release — India
```sql
SELECT country, release_year,
       COUNT(show_id) AS total_release,
       ROUND(
           COUNT(show_id)::numeric /
           (SELECT COUNT(show_id) FROM netflix WHERE country = 'India')::numeric * 100, 2
       ) AS avg_release
FROM netflix
WHERE country = 'India'
GROUP BY country, release_year
ORDER BY avg_release DESC
LIMIT 5;
```

---

### 11. All Documentary Movies
```sql
SELECT *
FROM netflix
WHERE listed_in LIKE '%Documentaries';
```

---

### 12. Content Without a Director
```sql
SELECT *
FROM netflix
WHERE director IS NULL;
```

---

### 13. Movies Featuring 'Salman Khan' in the Last 10 Years
```sql
SELECT *
FROM netflix
WHERE casts LIKE '%Salman Khan%'
  AND release_year > EXTRACT(YEAR FROM CURRENT_DATE) - 10;
```

---

### 14. Top 10 Actors in Indian-Produced Content
```sql
SELECT UNNEST(STRING_TO_ARRAY(casts, ',')) AS actor,
       COUNT(*)
FROM netflix
WHERE country = 'India'
GROUP BY actor
ORDER BY COUNT(*) DESC
LIMIT 10;
```

---

### 15. Content Categorization by Keywords ('Kill' / 'Violence')
```sql
SELECT category, COUNT(*) AS content_count
FROM (
    SELECT
        CASE
            WHEN description ILIKE '%kill%' OR description ILIKE '%violence%' THEN 'Bad'
            ELSE 'Good'
        END AS category
    FROM netflix
) AS categorized_content
GROUP BY category;
```

---

## Key Findings

| Area | Insight |
|---|---|
| **Content Mix** | Movies make up the majority of Netflix's catalog |
| **Ratings** | TV-MA and TV-14 are the most prevalent ratings across content types |
| **Top Country** | The United States leads in total content volume |
| **India Trends** | India shows consistent growth in content releases over recent years |
| **Content Safety** | A notable portion of titles contain keywords associated with violence |

---

## Tools & Technologies

- **Database:** PostgreSQL
- **Query Tool:** pgAdmin 4
- **Skills Used:** Window functions, CTEs, `UNNEST`, `STRING_TO_ARRAY`, `SPLIT_PART`, date parsing, pattern matching

---

