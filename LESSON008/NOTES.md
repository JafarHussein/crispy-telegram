# Altering the data type of a table

CREATE TABLE cars(
    car_name VARCHAR(50) NOT NULL,
    brand VARCHAR(50) NOT NULL,
    model VARCHAR(50) NOT NULL,
    color VARCHAR(20) NOT NULL
    year INT NOT NULL
);

- Changing the data type of year from INT to VARCHAR

    ALTER TABLE cars ALTER COLUMN year TYPE VARCHAR(4);

- changing the maximum characters allowed for the column colors

    ALTER TABLE cars ALTER COLUMN colors TYPE VARCHAR(30)

