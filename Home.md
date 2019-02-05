# Welcome to the ABDJINIX wiki!

## What is our project

Our project consists in creating a DataBase Management System from Scratch. For that, we will be implementing a MiniSQL Engine on the first phase of the project,and a MiniSQL Server on the second one.

## Decisions taken

**- Database and tables format:**

* One directory for each database and two tables per database, saving the information as follows: root/data/bd1,bd2
* Each table will store info corresponding to names, email, phone number and age of a person
* Format: TXT and data separated by ";"

**- Functions: **

* Using the File System Abstraction: Create, load, drop, save, open, close, update
* Queries are executed from the client
* Database applies changes after the execution of every query

**- Structure: **

* One library for the engine
* One library for parsing the queries


