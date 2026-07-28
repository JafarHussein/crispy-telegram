What is NULL in postgresql
- NULL means unknown or missing value, not zero and not an empty string
-it represents absence of data 

Example:

emaill=NULL --email is unknown

2. NULL is not the same as 0 Or Empty String

Null- Unknown/ not provided

0- valid Number

""- Valid text

3.How NULL WORKS IN COMPARISON

- any comparison with NULL results in NULL

SELECT NULL = 2 - This returns NULL


SELECT * FROM user WHERE email is NULL; - This is the correct way to compare when using null 

# Note , when making comparison using null you don't use = you use is 


4.NULL IN WHERE 

when running a query using where and the column is null, the row will be ignored

SELECT * FROM students WHERE marks >= 60;

in this particular query if the marks is null, the whole row is ignored

SELECT AVG(marks) FROM students;




