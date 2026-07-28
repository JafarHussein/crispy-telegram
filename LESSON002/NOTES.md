How to design a table and choose data types

[step 1:understanding a table]

1. A table is like a spreadsheet: it has rows(records) and columns(fields)

2.Each column stores a specific type of data

3.A primary key uniquely identifies each key

Example

A student table might have
  
  id-Primary key
  name
  age
  enroll_date

Data types

1. Interger types

SMALLINT
INT,
BIGINT

2.Decimal Types

 Numeric(p,s)
 Real
3. Character types
VARCHAR(n)
CHAR(n)
TEXT-unlimited length

4.Date & time types

DATE-Stores date only

TIMESTAMP- stores date & time

5.Boolean Type

boolean values-True or false

6.JSONB
if your column stores dynamic or semi structured data

TABLE DESIGN

1.Identify the primary key first-This uniquely identifies each record

2.Normalize your table to avoid redudant data

3.Use foreign keys to maintain relationships between tables

4.Avoid using unnecessary large data types for small data

5.Add NOT NULL constraint for mandatory fields enforce data intergrity

   CREATE DATABASE schoolDB;
   CREATE TABLE students(
    student_id SERIAL PRIMARY KEY,
    first_name VARCHAR(20) NOT NULL,
    last_name VARCHAR(20) NOT NULL,
    age SMALLINT,
    email VARCHAR(50) UNIQUE,
    enroll_date DATE DEFAULT CURRENT_DATE
   );

   
SERIAL - is a special data type that tell the database to create an integer , auto increment and sets the the row to default


