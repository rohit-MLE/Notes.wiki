<html>
<body>
<!--StartFragment-->

Operator | Condition | Example
-- | -- | --
= | Case sensitive exact string comparison (notice the single equals) | col_name = "abc"
!= or <> | Case sensitive exact string inequality comparison | col_name != "abcd"
LIKE | Case insensitive exact string comparison | col_name LIKE "ABC"
NOT LIKE | Case insensitive exact string inequality comparison | col_name NOT LIKE "ABCD"
% | Used anywhere in a string to match a sequence of zero or more characters (only with LIKE or NOT LIKE) | col_name LIKE "%AT%"(matches "AT", "ATTIC", "CAT" or even "BATS")
_ | Used anywhere in a string to match a single character (only with LIKE or NOT LIKE) | col_name LIKE "AN_"(matches "AND", but not "AN")
IN (…) | String exists in a list | col_name IN ("A", "B", "C")
NOT IN (…) | String does not exist in a list | col_name NOT IN ("D", "E", "F")

<!--EndFragment-->

<!--StartFragment-->
SELECT * FROM Movies WHERE Title like "%Toy%";
<html>
<body>
<!--StartFragment-->

Id | Title | Director | Year | Length_minutes
-- | -- | -- | -- | --
1 | Toy Story | John Lasseter | 1995 | 81
3 | Toy Story 2 | John Lasseter | 1999 | 93
11 | Toy Story 3 | Lee Unkrich | 2010 | 103

<!--EndFragment-->
</body>
</html>

SELECT * FROM Movies WHERE Director like "John Lasseter";

<html>
<body>
<!--StartFragment-->

Id | Title | Director | Year | Length_minutes
-- | -- | -- | -- | --
1 | Toy Story | John Lasseter | 1995 | 81
2 | A Bug's Life | John Lasseter | 1998 | 95
3 | Toy Story 2 | John Lasseter | 1999 | 93
7 | Cars | John Lasseter | 2006 | 117
12 | Cars 2 | John Lasseter | 2011 | 120

<!--EndFragment-->
</body>
</html>


SELECT * FROM Movies WHERE Director NOT LIKE "John Lasseter";
<html>
<body>
<!--StartFragment-->

Id | Title | Director | Year | Length_minutes
-- | -- | -- | -- | --
4 | Monsters, Inc. | Pete Docter | 2001 | 92
5 | Finding Nemo | Andrew Stanton | 2003 | 107
6 | The Incredibles | Brad Bird | 2004 | 116
8 | Ratatouille | Brad Bird | 2007 | 115
9 | WALL-E | Andrew Stanton | 2008 | 104
10 | Up | Pete Docter | 2009 | 101
11 | Toy Story 3 | Lee Unkrich | 2010 | 103
13 | Brave | Brenda Chapman | 2012 | 102
14 | Monsters University | Dan Scanlon | 2013 | 110
87 | WALL-G | Brenda Chapman | 2042 | 97

<!--EndFragment-->
</body>
</html>

SELECT * FROM Movies WHERE Title LIKE "WALL-%";

<html>
<body>
<!--StartFragment-->

Id | Title | Director | Year | Length_minutes
-- | -- | -- | -- | --
9 | WALL-E | Andrew Stanton | 2008 | 104
87 | WALL-G | Brenda Chapman | 2042 | 97

<!--EndFragment-->
</body>
</html>

SELECT DISTINCT director FROM movies
ORDER BY director ASC;

<html>
<body>
<!--StartFragment-->

Director
--
Andrew Stanton
Brad Bird
Brenda Chapman
Dan Scanlon
John Lasseter
Lee Unkrich
Pete Docter

<!--EndFragment-->
</body>
</html>

SELECT * FROM movies ORDER BY year DESC LIMIT 4;
<html>
<body>
<!--StartFragment-->

Id | Title | Director | Year | Length_minutes
-- | -- | -- | -- | --
5 | Monsters University | Dan Scanlon | 2013 | 110
13 | Brave | Brenda Chapman | 2012 | 102
9 | Cars 2 | John Lasseter | 2011 | 120
7 | Toy Story 3 | Lee Unkrich | 2010 | 103

<!--EndFragment-->
</body>
</html>

SELECT * FROM movies ORDER BY title ASC LIMIT 5;
<html>
<body>
<!--StartFragment-->

Id | Title | Director | Year | Length_minutes
-- | -- | -- | -- | --
6 | A Bug's Life | John Lasseter | 1998 | 95
13 | Brave | Brenda Chapman | 2012 | 102
11 | Cars | John Lasseter | 2006 | 117
9 | Cars 2 | John Lasseter | 2011 | 120
4 | Finding Nemo | Andrew Stanton | 2003 | 107

<!--EndFragment-->
</body>
</html>

SELECT title FROM movies
ORDER BY title ASC
LIMIT 5 OFFSET 5;

<html>
<body>
<!--StartFragment-->

Title
--
Monsters University
Monsters, Inc.
Ratatouille
The Incredibles
Toy Story

<!--EndFragment-->
</body>
</html>

SELECT city, population FROM north_american_cities
WHERE country LIKE "Mexico"
ORDER BY population DESC
LIMIT 2;

<html>
<body>
<!--StartFragment-->

City | Population
-- | --
Mexico City | 8555500
Ecatepec de Morelos | 1742000

<!--EndFragment-->
</body>
</html>

SELECT title, Domestic_sales, International_sales FROM movies INNER JOIN Boxoffice ON Movies.ID = Boxoffice.Movie_id;
<html>
<body>
<!--StartFragment-->

Title | Domestic_sales | International_sales
-- | -- | --
Finding Nemo | 380843261 | 555900000
Monsters University | 268492764 | 475066843
Ratatouille | 206445654 | 417277164
Cars 2 | 191452396 | 368400000
Toy Story 2 | 245852179 | 239163000
The Incredibles | 261441092 | 370001000
WALL-E | 223808164 | 297503696
Toy Story 3 | 415004880 | 648167031
Toy Story | 191796233 | 170162503
Cars | 244082982 | 217900167

<!--EndFragment-->
</body>
</html>
SELECT title, Domestic_sales, International_sales FROM movies INNER JOIN Boxoffice ON Movies.ID = Boxoffice.Movie_id
WHERE International_sales > Domestic_sales;

<html>
<body>
<!--StartFragment-->

Title | Domestic_sales | International_sales
-- | -- | --
Finding Nemo | 380843261 | 555900000
Monsters University | 268492764 | 475066843
Ratatouille | 206445654 | 417277164
Cars 2 | 191452396 | 368400000
The Incredibles | 261441092 | 370001000
WALL-E | 223808164 | 297503696
Toy Story 3 | 415004880 | 648167031
Up | 293004164 | 438338580
A Bug's Life | 162798565 | 200600000
Brave | 237283207 | 301700000

<!--EndFragment-->
</body>
</html>
Depending on how you want to analyze the data, the INNER JOIN we used last lesson might not be sufficient because the resulting table only contains data that belongs in both of the tables.

If the two tables have asymmetric data, which can easily happen when data is entered in different stages, then we would have to use a LEFT JOIN, RIGHT JOIN or FULL JOIN instead to ensure that the data you need is not left out of the results.

Like the INNER JOIN these three new joins have to specify which column to join the data on.
When joining table A to table B, a LEFT JOIN simply includes rows from A regardless of whether a matching row is found in B. The RIGHT JOIN is the same, but reversed, keeping rows in B regardless of whether a match is found in A. Finally, a FULL JOIN simply means that rows from both tables are kept, regardless of whether a matching row exists in the other table.

When using any of these new joins, you will likely have to write additional logic to deal with NULLs in the result and constraints (more on this in the next lesson).

Building table
<html>
<body>
<!--StartFragment-->

Building_name | Capacity
-- | --
1e | 24
1w | 32
2e | 16
2w | 20

<!--EndFragment-->
</body>
</html>

Employee table
<html>
<body>
<!--StartFragment-->

Role | Name | Building | Years_employed
-- | -- | -- | --
Engineer | Becky A. | 1e | 4
Engineer | Dan B. | 1e | 2
Engineer | Sharon F. | 1e | 6
Engineer | Dan M. | 1e | 4
Engineer | Malcom S. | 1e | 1
Artist | Tylar S. | 2w | 2
Artist | Sherman D. | 2w | 8
Artist | Jakob J. | 2w | 6
Artist | Lillia A. | 2w | 7
Artist | Brandon J. | 2w | 7
Manager | Scott K. | 1e | 9
Manager | Shirlee M. | 1e | 3
Manager | Daria O. | 2w | 6

<!--EndFragment-->
</body>
</html>

SELECT DISTINCT building_name, role 
FROM buildings 
  LEFT JOIN employees
    ON building_name = building;

<html>
<body>
<!--StartFragment-->

Building_name | Role
-- | --
1e | Engineer
1e | Manager
1w |  
2e |  
2w | Artist
2w | Manager

<!--EndFragment-->
</body>
</html>
SELECT name, role FROM employees WHERE building IS NULL;
<html>
<body>
<!--StartFragment-->

Name | Role
-- | --
Yancy I. | Engineer
Oliver P. | Artist

<!--EndFragment-->
</body>
</html>
SELECT DISTINCT building_name
FROM buildings 
  LEFT JOIN employees
    ON building_name = building
WHERE role IS NULL;

<html>
<body>
<!--StartFragment-->

Building_name
--
1w
2e

<!--EndFragment-->
</body>
</html>
<!--EndFragment-->
</body>
</html>