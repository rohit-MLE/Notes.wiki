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

<!--EndFragment-->
</body>
</html>