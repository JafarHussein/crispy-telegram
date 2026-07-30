# OPERATORS IN THE WHERE CLAUSE

= equal to
< less than
> greater than
<= less than or equal to
>= greater than or equal to
<> not equal to
!= not equal to
LIKE check if a value matches a pattern
ILIKE checks if a value matches a pattern
AND logical and
OR logical or
IN checks if a value matches any value within a provided list
BETWEEN specifies a range
IS NULL check if a value is null


1. Equal to(=)
- This is used when you want to return all records where a column is equal to a specific value

    SELECT * FROM cars WHERE brand='volvo';

2.Less than(<)

- The operator < is used when you want to return all records where a column is less than a specified value

    SELECT * FROM cars WHERE year < 1965;

3.Greater than(>)

- The operator greater than is used to return all records where a column is greater than a specified value

    SELECT * FROM cars WHERE year > 2000;

4.Less than or Equal to (<=)

-The operator <= is used to return all records where a column is less than or equal to a specified value

    SELECT * FROM cars  WHERE year <= 2005;

5.Greater than or equal to(>=)

- This is used to return all records where a column is greater than or equal to a specified value

    SELECT * FROM cars WHERE year >= 2005:

6. Not equal (<>)

- The operator <> is used when you want to return all records where a column is not equal to a specified value

    SELECT * FROM cars WHERE brand <> 'volvo';


7.LIKE

- The operator LIKE is used when you want to return all records where a column is a specified value

    SELECT * FROM cars WHERE brand LIKE 'M%';

    This returns all records where the model starts with capital M


    SELECT * FROM students WHERE first_name LIKE '_b';

    -This returns all first names where the second character is b


8.ILIKE

the operator ILIKE does the same thing as LIKE the only difference is that ILIKE is case insensitive

    SELECT * FROM cars WHERE brand ILIKE 'm%'-This returns all the cars where the brand name startes with m either capital or small m

9.AND

-This is used when you want to check more than one condition

    SELECT * FROM cars WHERE brand='volvo' AND year=1970;


10.OR

- This operator returns true if at leats one condition is true in a set of conditions

    SELECT * FROM cars WHERE  brand='volvo' or year=1970;


11. IN

- If a value is present in a list, then it returns all record in regards to that value

    SELECT * FROM cars WHERE brand IN ('volvo','mercedes','Ford');

12. BETWEEN
- This is used to specify a range

    SELECT * FROM cars WHERE year BETWEEN 2000 AND 2026;

13.IS NULL

-This is used to check the value of a column is null

    SELECT * FROM cars WHERE brand IS NULL;

14. NOT is used to negate

    SELECT * FROM cars WHERE brand NOT LIKE 'M%';

    SELECT * FROM students WHERE marks NOT BETWEEN 90 AND 100;