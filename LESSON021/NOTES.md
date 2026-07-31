# AVG FUNCTION

-This returns the average value of a numeric column

    SELECT AVG(price) FROM products;

    NULL values are ignored

-To round the results from the AVG function we can use NUMERIC(X,Y)

        X-Number of total digits
        Y-number of decimal places


        SELECT AVG(price)::NUMERIC(10,2) FROM products;