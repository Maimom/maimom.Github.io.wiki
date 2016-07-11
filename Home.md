
# SQL Tricks !
---------------------------------------------------------------------------
###SQL TO FIND OUT ALL THE TABLES,VIEWS,STORED PROCEDURE
    SELECT * FROM  sysobjects 
    SELECT * FROM  sys.all_objects
    SELECT DISTINCT TYPE , TYPE_DESC FROM sys.all_objects

###SQL TO FIND OUT ALL THE COLUMNS IN ALL THE TABLES 
    SELECT * FROM  sys.all_columns 
    SELECT OBJECT_NAME(OBJECT_ID) as [Table Name],name from sys.all_columns  order by  [Table Name]

###SQL TO FIND OUT ALL stored procedure
    SELECT * FROM  sys.procedures
    SELECT * FROM  sys.all_sql_modules

###USING DATA TYPE TABLE 
    DECLARE @MYTABLE AS TABLE
    (
    Name varchar(20),
    RollNo int
    )
    insert into @MYTABLE values('MAIMOM',101),('MEEMI',102)
    SELECT * FROM @MYTABLE
###CASE SENSITIVE SEARCH IN SQL USING COLLATE Latin1_General_CS_AS
    CREATE TABLE student (name varchar(25))
    go
    insert into student values('MICHAEL'),('Michael'),('michael')
    go
    SELECT * FROM student WHERE name  COLLATE Latin1_General_CS_AS = 'michael'
    SELECT * FROM student WHERE name  = 'michael'
 
###Few more additional before I wind up for today !
    SELECT * from sys.tables 
    SELECT * from sysobjects where type ='U'
    SELECT name , type from sys.objects where type = 'P'
    SELECT * from sys.tables 
    SELECT * from sysobjects where type ='U'
    SELECT * from sys.tables
    SELECT * from sys.sql_modules
    SELECT * from sys.views
    SELECT OBJECT_DEFINITION,OBJECT_ID,OBJECT_NAME,OBJECT_SCHEMA_NAME

