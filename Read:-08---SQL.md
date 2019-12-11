https://sqlbolt.com/

## Intro
- SQL: language designed to work with databases
  - Allows technical/non- users to query/manipulate/transform data from relational database
  - SQL Databases allow safe/scalable storage
  - SQL database examples: MySQL, Microsoft SQL Server, Postgres
- Relational database: a collection of related 2D tables (similar to Excel spreadsheets)
  - By using relational databases, we can answer specific questions about the data as a whole that help us make better decisions in the long run

## Lesson 1: SELECT Queries
- To retrieve data from SQL database
  - SELECT statements (AKA queries)
    - Declares what data we are looking for, where to find it in database, how to transform it before it's returned (optional)
  - Select query for specific column
    - ```
      SELECT column, another_column, ...
      FROM mytable;
      ```
    - Result of this query will be 2D set of rows/columns (copy of the table) but only for the requested columns
    - To retrieve all columns, 
    - ```
      SELECT *
      FROM mytable;

## Lesson 2: Queries with constraints (Pt. 1)
- The above process `SELECT column, another column FROM mytable` will become largely inefficient with larger datasets
- WHERE clause in query filters results from being returned 
- Clause can be applied to each row of data by checking column values to determine if returned in result
  - ```
    SELECT column, another_column, ...
    FROM mytable
    WHERE _condition_
         AND/OR _anothercondition_
    ```
  - More complex clauses constructed by joining AND/OR logical keywords 
- Operators =, !=, <, <=
- BETWEEN ... AND ...(number in range between two specified values)
- NOT BETWEEN ... AND ...
- IN (number exists in a list)
- Not required to capitalize SQL syntax, but is recommended to distinguish between data and syntax

## Lesson 3: Queries with constraints (Pt. 2)
- Text-data specific operators
  - = : case sensitive exact string comparison
  - != or <> : case sensitive inequality string comparison
  - LIKE : case insensitive exact string comparison
  - NOT LIKE : case insensitive string inequality 
  - % : used anywhere in string to match sequence of zero or more chars (LIKE %AT% matches AT)
  - `-` : used in string to match single char (LIKE AN_ matches AND but not AN)
  - IN (...) : string exists in list
  - NOT IN (...) : string doesn't exist 

## Lesson 4: Filtering and sorting query results 
- DISTINCT expression: discard rows that have a duplicate column value (discard duplicate rows)
  - SELECT DISTINCT column, another_column, ...
  - FROM mytable
  - WHERE condition(s);
- Ordering results
  - Most data unordered in reality - becomes increasingly difficult to sort larger datasets 
  - ORDER BY expression: sorts results by given column in ascending/descending order
    - ORDER BY column ASC/DESC;
- Limiting results to a subset
  - LIMIT or OFFSET: clauses added to ORDER BY to indicate results you care about
    - LIMIT: reduces number of rows to return

## Lesson 13: 

## Lesson 14: 

## Lesson 15: 

## Lesson 16: 

## Lesson 17: 

## Lesson 18: 