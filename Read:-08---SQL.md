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
    - OFFSET: will list whatever is desired + value adjusted from start of results

So far, we know SELECT, FROM, WHERE, ORDER BY ASC/DESC, LIMIT OFFSET

## Lesson 13: Inserting rows
- Database schema: describes structure of each table, and the datatypes that each column can contain; allows databases to be efficient by being consistent
  - Ex. in movies table, values in Year must be integer and values in Title must be string
- Inserting new data
  - INSERT statement
    - Declares which table to write to, columns of data to be filled, and 1+ rows to insert
    - INSERT INTO mytable (column, another column) VALUES (value/expr, value/expr)
      - Values must match number of columns 

## Lesson 14: Updating rows
- Similar to INSERT INTO, you can UPDATE mytable
- SET column = value/expr, othercolumn = value/expr
- WHERE condition;

## Lesson 15: Deleting rows
- DELETE statement - describes table to act on
- WHERE: dictates which rows to delete
  - If WHERE not included, all rows will be deleted
- Like UPDATE, run constraint in a SELECT query first to ensure right rows are being removed

## Lesson 16: Creating tables
- CREATE TABLE IF NOT EXISTS
- Use when new entities and relationships to store in database
- Structure of new table defined by table schema, which defines series of columns
  - Each column has name, type of data allowed in that column, optional table constraint on values being inserted, and optional default value
  - If a table already exists with the name given, error will be thrown, so IF NOT EXISTS should be included
  - Data types
    - INTEGER, BOOLEAN
    - FLOAT, DOUBLE, REAL
    - CHARACTER(max characters can store), VARCHAR(max), TEXT
    - DATE, DATETIME
    - BLOB - SQL can store data in blobs in database (metadata stuff idk)
- Table constraints: each column can have constraints on it which limit what values can be inserted
  - PRIMARY KEY: values in this column are unique, and each value can be used to id a single row
  - AUTOINCREMENT: value automatically filled in and incremented with each row insertion (not supported for all database types)
  - UNIQUE: values in this column have to be unique (not the same as PRIMARY KEY, which id's the whole row itself)
  - NOT NULL: inserted value cannot be null
  - CHECK (expression): runs expression before insertion to check if valid or not 
  - FOREIGN KEY: each value in this column corresponds to another value in a column in another table

## Lesson 17: Altering tables
- ALTER TABLE statement to add/remove/modify columns and table constraints
- ALTER TABLE mytable
- Add columns
  - ADD column Datatype OptionalTableConstraint
    - DEFAULT default_value;
- Remove columns
  - ALTER TABLE mytable
  - DROP columnname;
- Rename table
  - ALTER TABLE mytable
  - RENAME TO newtablename;

## Lesson 18: Dropping tables
- DROP TABLE IF EXISTS nameoftable;
  - Deletes whole table including all data and metadata
  - If another table dependent on current table being removed (FOREIGN KEY dependency), then will have to update all dependent tables first to remove dependent rows or remove those tables entirely