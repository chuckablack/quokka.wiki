### Overview

Quokka uses a database to store information about devices, hosts, services, time-series data regarding status, hourly summary data of statuses, events, response data from packet captures, port scans, and traceroutes, as well as status of remote workers.

The database type chosen for holding this data is SQL. Quokka has been tested with both SQLite3 (a small DB used mainly for small testing) and Postgresql (an open source production-ready DB). The VM that ships with quokka is using Postgresql (often shortened verbally to just "postgres").

SQL databases are considered "relational", in that different tables can hold separate, but related, information, and functionality is often implemented when multiple tables are "joined". However, quokka chooses to keep things as simple as possible, so relationships are few, generally in the form of a main table (e.g. devices) being referenced in a time-series data table (e.g. device-status).

### SQLAlchemy

SQLAlchemy is one of the most popular python projects for allowing developers to interface with SQL databases from Python. In fact, it is so popular that even Flask has its own package, 'flask_sqlalchemy', which quokka uses for its SQL access.

The general idea with SQLAlchemy is that you define Python _classes_, which inherit from SQLAlchemy classes, giving these classes the ability to perform create, read, update, and delete (often called CRUD) operations of data in the database. In general, these classes map to SQL tables. When you create an object of this type, and then do a commit, SQLAlchemy performs all the hard work of writing the data to the database.

The same is true if you are reading from the database; you can set filters, order the results, etc., and SQLAlchemy will perform the associated SQL operations on the DB and return you the results, in Python objects.

Quite often in quokka, those objects are translated into simpler Python data structures, without all of the object-oriented and SQL-database-oriented information, for ease of use and manipulation.