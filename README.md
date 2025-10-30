Java Applications Using JDBC for Database Connectivity, CRUD Operations, and MVC Architecture

Structure:
PartA_ConnectAndFetch - simple program to connect and fetch data from one table.
PartB_CRUD_Product - menu-driven CRUD operations with transaction handling.
PartC_StudentMVC - Student management app following MVC pattern.

IMPORTANT: Database connection parameters are placeholders. Replace DB_URL, DB_USER, DB_PASS in the files with your actual MySQL values.

Also include the SQL schema file `schema.sql` to create necessary tables.

How to compile and run (example):
1. Place MySQL JDBC connector jar in classpath (e.g., mysql-connector-java-x.x.x.jar).
2. javac -cp .:mysql-connector-java.jar PartA_ConnectAndFetch/ConnectAndFetch.java
3. java -cp .:mysql-connector-java.jar PartA_ConnectAndFetch.ConnectAndFetch

(For Windows use ';' instead of ':' in classpath)
