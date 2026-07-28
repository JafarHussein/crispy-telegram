INSERTING DATA INTO COLUMNS

    INSERT INTO tableName(column1, column2, column3) VALUES('ford','Mustang',1994)

The above query lets you add data to column1, column2 and column3. ford  is added to column1, mustang is added to column2 and 1994 is added to column3

Data must match column order, data types and the constraints mentioned in the schema of that particular table

2.Insertind data by specifying column names

INSERT INTO students(id, name,marks) VALUES(1,'amir',23); - This query adds data to specific columns

3.Inserting data into multiple rows at the same time

INSERT INTO tableName(column names) VALUES (row1),
                                           (row2),
                                           (row3),
                                           (row4),
                                           (row5);

