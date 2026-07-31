# SELECT DISTINCT STATEMENT

-A table sometimes has duplicate values and sometimes you only need distinc values from that table so you use SELECT DISTINCT

    SELECT DISTINCT country FROM customers;-This returns all the unique countries from the table customers


    SELECT COUNT(DISTINCT country) FROM customers;-This returns the count of all distinct countries from the table customers