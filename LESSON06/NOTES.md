# Altering a table 

1. Adding a column to an existing table

The ALTER TABLE is used to add, delete or modify columns in an existing table

    CREATE TABLE students(
        student_id SERIAL PRIMARY KEY,
        first_name VARCHAR(50) NOT NULL,
        last_name VARCHAR(50) NOT NULL,
        age SMALLINT NOT NULL,
        email VARCHAR(100) UNIQUE
    );

Lets alter the table above and add a new column for marks

    ALTER TABLE students ADD marks INT NOT NULL CHECK(marks BETWEEN 0 AND 100);

2.Using alter to delete a table column
 
    ALTER TABLE tableName DROP COLUMN columnName;


3.Renaming a column

        ALTER TABLE tableName RENAME COLUMN oldColumn TO newColumn


