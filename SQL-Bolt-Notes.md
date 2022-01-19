## SQL Notes

- A statement is a string of characters that the database recognizes as a valid command.
* CREATE TABLE creates a new table.
* INSERT INTO adds a new row to a table.
* SELECT queries data from a table.
* ALTER TABLE changes an existing table.
* UPDATE edits a row in a table.
* DELETE FROM deletes rows from a table.
* Constraints add information about how a column can be used.



## AS
```
SELECT name AS 'Titles'
FROM movies;
```
> Can you guess what AS does?
```
AS is a keyword in SQL that allows you to rename a column or table using an alias. The new name can be anything you want as long as you put it inside of single quotes. Here we renamed the name column as Titles.
```
> Some important things to note:
```
Although it’s not always necessary, it’s best practice to surround your aliases with single quotes.
When using AS, the columns are not being renamed in the table. The aliases only appear in the result.
```

* To showcase what the AS keyword does, select the name column and rename it with an alias of your choosing.
Place the alias inside single quotes, like so:
```
SELECT name AS '______'
FROM movies;
```
**Note in the result, that the name of the column is now your alias.**


## Distinct

> When we are examining data in a table, it can be helpful to know what distinct values exist in a particular column.
DISTINCT is used to return unique values in the output. It filters out all duplicate values in the specified column(s).
For instance,

```
SELECT DISTINCT tools
FROM inventory;
```


## Like I

- LIKE can be a useful operator when you want to compare similar values.
The movies table contains two films with similar titles, ‘Se7en’ and ‘Seven’.
How could we select all movies that start with ‘Se’ and end with ‘en’ and have exactly one character in the middle?
```
SELECT * 
FROM movies
WHERE name LIKE 'Se_en';
```

## Like II

- The percentage sign % is another wildcard character that can be used with LIKE.
This statement below filters the result set to only include movies with names that begin with the letter ‘A’:
```
SELECT * 
FROM movies
WHERE name LIKE 'A%';
```

Let’s try one more.
Edit the query so that it selects all the information about the movie titles that begin with the word ‘The’.
You might need a space in there!


```
SELECT *
FROM movies
WHERE name LIKE 'The %';
```


## Is Null

* By this point of the lesson, you might have noticed that there are a few missing values in the movies table. More often than not, the data you encounter will have missing values.
* Unknown values are indicated by NULL.
* It is not possible to test for NULL values with comparison operators, such as = and !=.
Instead, we will have to use these operators:
- IS NULL
- IS NOT NULL
> To filter for all movies with an IMDb rating:
```
SELECT name
FROM movies
WHERE imdb_rating IS NOT NULL;
```

## Instructions
1.
Now let’s do the opposite.
Write a query to find all the movies without an IMDb rating.
Select only the name column!



Combining your knowledge of LIMIT and ORDER BY, write a query that returns the top 3 highest rated movies.
Select all the columns.
select * from movies ORDER BY imdb_rating DESC LIMIT 3;



Remove the previous query.
In the last exercise, we were able to get the average price of an app ($2.02365) using this query:
SELECT AVG(price)
FROM fake_apps;
Now, let’s edit this query so that it rounds this result to 2 decimal places.
This is a tricky one!


SELECT ROUND(AVG(price), 2)
FROM fake_apps;




SELECT orders.order_id,

   customers.customer_name

FROM orders

JOIN customers

  ON orders.customer_id = customers.customer_id;




Left Joins

What if we want to combine two tables and keep some of the un-matched rows?
SQL lets us do this through a command called LEFT JOIN. A left join will keep all rows from the first table, regardless of whether there is a matching row in the second table.
Consider the following animation:
SELECT *

FROM newspaper

LEFT JOIN online

ON newspaper.id = online.id;



Which of the following is true about the HAVING clause?

Similar to the WHERE clause but is used for columns rather than groups.




-- First query

SELECT *

FROM newspaper

LEFT JOIN online

ON newspaper.id = online.id;

-- Second query

SELECT *

FROM newspaper

LEFT JOIN online

ON newspaper.id = online.id

WHERE online.id IS NULL;






A 

VIEW

 is a virtual table, through which a selective portion of the data from one or more tables can be seen. A view do not contain data of their own. They are used to restrict access to the database or to hide data complexity. A view is stored as a SELECT statement in the database. DML operations on a view like INSERT, UPDATE, DELETE affects the data in the original table upon which the view is based.



Find all the Toy Story movies ✓


SELECT title, director FROM movies
WHERE title LIKE "Toy Story%"



Find all the WALL-* movies 


SELECT * FROM movies
WHERE title LIKE "WALL-_"


1.List all directors of Pixar movies (alphabetically), without duplicates 

SELECT DISTINCT director FROM movies
ORDER BY director ASC;


2.List the last four Pixar movies released (ordered from most recent to least) ✓

SELECT title, year FROM movies
ORDER BY year DESC
LIMIT 4;

List the first five Pixar movies sorted alphabetically ✓

SELECT title FROM movies
ORDER BY title ASC
LIMIT 5;



3.List the next five Pixar movies sorted alphabetically 
SELECT title FROM movies
ORDER BY title ASC
LIMIT 5 OFFSET 5;



Order all the cities in the United States by their latitude from north to south

SELECT city, latitude FROM north_american_cities
WHERE country = "United States"
ORDER BY latitude DESC;

List all the cities west of Chicago, ordered from west to east ✓


SELECT city, longitude FROM north_american_cities
WHERE longitude < -87.629798
ORDER BY longitude ASC;



List the two largest cities in Mexico (by population) ✓


SELECT city, population FROM north_american_cities
WHERE country LIKE "Mexico"
ORDER BY population DESC
LIMIT 2;


List the third and fourth largest cities (by population) in the United States and their population ✓
SELECT city, population FROM north_american_cities
WHERE country LIKE "United States"
ORDER BY population DESC
LIMIT 2 OFFSET 2;




Find the domestic and international sales for each movie
SELECT title, domestic_sales, international_sales
FROM movies
JOIN boxoffice
ON movies.id = boxoffice.movie_id;



Show the sales numbers for each movie that did better internationally rather than domestically ✓.
SELECT title, domestic_sales, international_sales
FROM movies
JOIN boxoffice
ON movies.id = boxoffice.movie_id
WHERE international_sales > domestic_sales;




List all the movies by their ratings in descending order ✓
SELECT title, rating
FROM movies
JOIN boxoffice
ON movies.id = boxoffice.movie_id
ORDER BY rating DESC;


Find the list of all buildings that have employees 


SELECT DISTINCT building FROM employees;



List all buildings and the distinct employee roles in each building (including empty buildings) ;
SELECT DISTINCT building_name, role
FROM buildings
LEFT JOIN employees
ON building_name = building;



Find the name and role of all employees who have not been assigned to a building 


SELECT name, role FROM employees
WHERE building IS NULL;


Find the names of the buildings that hold no employees ✓

SELECT DISTINCT building_name
FROM buildings
LEFT JOIN employees
ON building_name = building
WHERE role IS NULL;



List all movies and their combined sales in millions of dollars ✓

SELECT title, (domestic_sales + international_sales) / 1000000 AS gross_sales_millions
FROM movies
JOIN boxoffice
ON movies.id = boxoffice.movie_id;

List all movies and their ratings in percent ✓
SELECT title, rating * 10 AS rating_percent
FROM movies
JOIN boxoffice
ON movies.id = boxoffice.movie_id;


List all movies that were released on even number years ✓
SELECT title, year
FROM movies
WHERE year % 2 = 0;


Find the longest time that an employee has been at the studio ✓
SELECT MAX(years_employed) as Max_years_employed
FROM employees;

Find the total number of employee years worked in each building


SELECT role, AVG(years_employed) as Average_years_employed
FROM employees
GROUP BY role;


Find the total number of employee years worked in each building ✓
SELECT building, SUM(years_employed) as Total_years_employed
FROM employees
GROUP BY building;

Find the number of Employees of each role in the studio
SELECT role, COUNT(*) as Number_of_artists
FROM employees
WHERE role = "Artist"


Find the total number of years employed by all Engineer
SELECT role, COUNT(*)
FROM employees
GROUP BY role;


Find the total number of years employed by all Engineers ✓
SELECT role, SUM(years_employed)
FROM employees
GROUP BY role
HAVING role = "Engineer"




Find the number of movies each director has directed 

select count(title),director from movies group by(Director);



Find the total domestic and international sales that can be attributed to each director ✓
SELECT director, SUM(domestic_sales + international_sales) as Cumulative_sales_from_all_movies
FROM movies
INNER JOIN boxoffice
ON movies.id = boxoffice.movie_id
GROUP BY director;


Toy Story 4 has been released to critical acclaim! It had a rating of 8.7, and made 340 million domestically and 270 million internationally. Add the record to the BoxOffice table
INSERT INTO boxoffice VALUES (4, 8.7, 340000000, 270000000);



The director for A Bug's Life is incorrect, it was actually directed by John Lasseter
UPDATE movies
SET director = "John Lasseter"
WHERE id = 2



Both the title and director for Toy Story 8 is incorrect! The title should be "Toy Story 3" and it was directed by Lee Unkrich ✓

UPDATE movies
SET title = "Toy Story 3", director = "Lee Unkrich"
WHERE id = 11;


This database is getting too big, lets's remove all movies that were released before 2005.
DELETE FROM movies
where year < 2005;

Andrew Stanton has also left the studio, so please remove all movies directed by him.





SELECT DISTINCT b.color FROM boats b, reserves r, sailors s WHERE s.sname = 'Dustin' AND s.sid = r.sid AND r.bid = b.bid;
 

  
