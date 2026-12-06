###### Types of Databases
	relational databases (SQL)
		store structured data
		stored in rows and columns
	non-relational  databases
		store data in a non-tabular form
		used when data received can vary greatly in its format
		but need to be collected and organised in the same place
###### Benefits of SQL
	Fast
	Easy to learn
	reliable
	Flexible
###### Database Statements
	CREATE DATABASE database_name;
	SHOW DATABASES;
	USE database_name;
	DROP DATABASE database_name;
###### Table Statements
	CREATE TABLE table_name;
	SHOW TABLES;
	DESCRIBE table_name;
	ALTER TABLE table_name;
	DROP TABLE table_name;
#### CRUD Operations
###### CREATE OPERATION
	INSERT INTO
		create new records in a db
###### READ OPERATION
	SELECT
		used to retrieve information from a table
###### UPDATE OPERATION
	UPDATE
		modify an existing record within a table
###### DELETE OPERATION
	DELETE
		used to remove a record from a table

#### Clauses

###### DISTINCT
	used to avoid duplicate records when doing a query
###### GROUP BY
	aggregates data from multiple records and groups the query results
	in columns.
###### ORDER BY
	used to sort the records returned
###### HAVING
	used with other clauses to filter groups or results of records based
	on a condition
#### Operators
	Logical Operators: TRUE, FALSE
	LIKE : to match patterns
	AND : to chain conditions
	OR : to chain conditions
	NOT: to reverse the value of a boolean operator
	BETWEEN: test if a value exists within a range
	=(Equal); != (not equal); <(less than); > (greater than)
#### Functions
	CONCAT() : used to add two or more string together
	GROUP_CONCAT(): used to concatenate data from multiple rows into one field
	SUBSTRING(): will retrieve substring from a string within a query, starting at
			determined position
	LENGTH(): returns the number of characters in a string
###### Aggregate Functions
	COUNT(): returns number of records within an expression
	SUM(): sums all values of a determined column
	MAX(): calculates the maximum value within a provided column
	MIN(): calculates the minimum value within a provided column