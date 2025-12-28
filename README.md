# Home Work 5

## Task 1

```sql
USE mydb;

SELECT od.*, (SELECT o.customer_id  FROM orders o WHERE od.order_id  = o.id) as customer
FROM order_details od;
```

![Query 1.1 Result](./p1.1.png)

## Task 2

```sql
USE mydb;

SELECT *
FROM order_details od
WHERE od.order_id IN (SELECT o.id FROM orders o WHERE o.shipper_id = 3);
```

![Query 2.1 Result](./p2.1.png)

## Task 3

```sql
SELECT tod.order_id , AVG(tod.quantity) as average_quantity
FROM (
	SELECT *
	FROM order_details od 
	WHERE od.quantity > 10
) as tod
GROUP BY tod.order_id;
```

![Query 3.1 Result](./p3.1.png)

## Task 4

```sql
WITH temp AS (
	SELECT * 
	FROM order_details od 
	WHERE od.quantity > 10
)
SELECT tod.order_id , AVG(tod.quantity) as average_quantity
FROM temp as tod
GROUP BY tod.order_id;
```

![Query 4.1 Result](./p4.1.png)

## Task 5
```sql
USE mydb;

DROP FUNCTION IF EXISTS division;

DELIMITER //

CREATE FUNCTION `division` (
    num1 FLOAT,
    num2 FLOAT
) RETURNS FLOAT
NO SQL
DETERMINISTIC
BEGIN
    DECLARE result FLOAT;
    
    IF num2 = 0 THEN
        RETURN NULL;
    END IF;
        
    SET result = num1 / num2;
    
    RETURN result;
END //

DELIMITER ;

SELECT mydb.division(2, 1) AS result;
```

![Query 4.1 Result](./p5.1.png)