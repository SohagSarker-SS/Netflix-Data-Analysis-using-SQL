# Netflix-Data-Analysis-using-SQL
## Project Overview
This project explores the Netflix Titles dataset using PostgreSQL. The goal is to demonstrate practical SQL analytics skills by answering real business-style questions such as:
- Movies vs TV Shows distribution
- Most common ratings by content type
- Country-wise content concentration
- Genre popularity
- Director/actor-based exploratio
- Time-based content additions
- Content labeling using NLP-style keyword rules
## Objective
The objective of this project is to analyze Netflix’s content catalog using SQL in order to identify trends in content type, ratings, genres, country-wise distribution, and release patterns. The analysis aims to demonstrate the ability to transform raw entertainment data into meaningful business insights using structured querying and analytical techniques.
## Dataset
The dataset includes key attributes:
- type (Movie / TV Show)
- title
- director, casts
- country
- date_added
- release_year
- rating, duration
- listed_in (genres)
- description
## SQL Techniques Used
- Aggregation (COUNT, GROUP BY)
- Window Functions (RANK, PARTITION BY)
- Text & string functions:
- ILIKE
- string_to_array()
- unnest()
- split_part()
- Date conversion:
- to_date()
- extract()
- CTEs (WITH clause) for classification logic
## Schema Design
A single table was created to store the dataset:
```sql
Create table netflix
(
	show_id Varchar(7),
	type varchar (20),
	title varchar (120),
	director varchar (250),
	casts varchar (900),
	country varchar (150),
	date_added varchar (50),
	release_year int,
	rating varchar (20),
	duration varchar (20),
	listed_in varchar (100),
	description varchar (300)
)
```
## Key Business Questions Answered
**Q1. Count the number of Movies vs TV Shows**
```sql
Select
type,
count (show_id) as total
from Netflix
Group by 1
```
**Q2. Find the most common rating for movies and TV shows**
```sql
Select
Type,
rating,
frequency
from(
	Select
	type,
	rating,
	count(*) as frequency,
	rank () over(partition by type order by count(*) desc)
	from Netflix
	Group by 1,2
	order by 1, 3 desc
)
where 
rank = 1
```
**Q3. List all movies released in a specific year (e.g., 2020)**
```sql
Select *
from netflix
where 
	type = 'Movie'
	and 
	release_year = 2020
```
**Q4.  Find the top 5 countries with the most content on Netflix**
```sql
Select
unnest(string_to_array(country, ',')) as new_country,
count(show_id) as number_of_contents,
rank () over (order by count(show_id)desc) as Rank
From netflix 
Group by 1
limit 5
```
**Q5. Identify the longest movie**
```sql
select 
title,
duration
from netflix
where type = 'Movie'
and duration = (select max(duration) from netflix)
```
**Q6. Find content added in the last 5 years**
```sql
Select
show_id,
title,
to_date (date_added, 'month dd, yyyy') as On_netflix_since
from netflix
where
to_date (date_added, 'month dd, yyyy') >= current_date - interval '5 years'
```
**Q7. Find all the movies/TV shows by director 'Rajiv Chilaka'**
```sql
---Approach-1
Select*
from(
	select
	show_id,
	title,
	unnest(string_to_array(director, ',')) as new_director
	from netflix 
)
where 
new_director = 'Rajiv Chilaka'

---Approach-2

select
	show_id,
	title
	from netflix 
	where director like '%Rajiv Chilaka%'
```
**Q.8 List all TV shows with more than 5 seasons**
```sql
Select
	show_id,
	title,
	duration
	---split_part (duration, ' ',1) :: numeric as Duration_int
	from netflix 
	where type='TV Show'
	and
	split_part (duration, ' ',1) :: numeric > 5
```
**Q9. Count the number of content items in each genre**
```sql
Select 
unnest(string_to_array (listed_in, ',')) as Genre,
count(show_id)
from netflix 
group by 1
```
**Q10. Find each year and the average numbers of content release in India on netflix. Return top 5 year with highest avg content release!**
```sql
select
	extract( year from to_date(date_added, 'month dd, yyyy')) as Year,
	count(show_id) as content_relseased,
	round(count(show_id)::numeric / (select count(*) from netflix where country = 'India')::numeric *100,2) as avg_in_India 
	from netflix
	where 
	country = 'India'
	Group by 1
	order by 3 desc
	limit 5
```
**Q11. List all movies that are documentaries**
```sql
Select * 
From (
	Select 
	show_id,
	title,
	unnest(string_to_array (listed_in, ',')) as Genre
	from netflix 
)
where 
Genre = 'Documentaries'

---- or 
Select 
	show_id,
	title
	from netflix 
	where 
	listed_in Ilike '%%documentaries%%'
```
**Q12. Find all content without a director**
```sql
Select * 
from netflix 
where director is null
```
**Q13. Find how many movies actor 'Salman Khan' appeared in last 10 years!**
```sql
Select
	show_id,
	title,
	casts,
	extract(year from(to_date(date_added, 'month dd, yyyy'))) as year_of_release
	from netflix 
	where 
	CASTS Ilike '%Salman Khan%'
	and
	extract(year from(to_date(date_added, 'month dd, yyyy'))) > extract (year from current_date) - 10
```
**Q14. Find the top 10 actors who have appeared in the highest number of movies produced in India.**
```sql
Select 
*
From(
	Select 
	Unnest(string_to_array(casts, ',')) as pure_casts,
	count (*) Times_appeared,
	Rank() over(order by count (*) desc ) as rank
	from netflix 
	where 
	country Ilike '%India%'
	Group by 1
)
where rank <=10
```
**Q15. Categorize the content based on the presence of the keywords 'kill' and 'violence' in the description field. Label content containing these keywords as 'Bad' and all other content as 'Good'. Count how many items fall into each category.**
```sql
with category_table as
(
	Select 
	Show_id,
	type,
	title,
	cASE 
	WHEN description ILIKE '%kill%' OR description ILIKE '%violence%' THEN 'Bad' else 'Good' end as Good_or_Bad
	from netflix 
	Group by 1,2,3,4
)
Select 
Good_or_Bad,
count(*) as Quantity
from category_table
Group by 1
```
## Author
**Sohag Sarker**<br>
MSc in Economics & Business Administration – Management Accounting<br>
University of Southern Denmark
