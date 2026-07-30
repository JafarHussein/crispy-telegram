# Removing a column from a table

    CREATE TABLE cars(
        car_name VARCHAR(100) NOT NULL,
        brand VARCHAR(100) NOT NULL,
        model VARCHAR(100) NOT NULL,
        color VARCHAR(30),
        year INT
    );

- Dropping a particular column

    ALTER TABLE cars DROP COLUMN color;