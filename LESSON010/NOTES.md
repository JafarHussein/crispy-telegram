# DELETE statement

- The DELETE statement is used to delete existing records in a table 

    CREATE TABLE cars(
        car_name VARCHAR(50),
        brand VARCHAR(50),
        model VARCHAR(50),
        color VARCHAR(30),
        year INT
    );

- Lets drop a few existing data from the table cars

    DELETE FROM cars WHERE brand='volvo';