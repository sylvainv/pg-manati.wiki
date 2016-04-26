# pg-manati documentation

pg-manati is an advanced access to a PostgreSQL database using REST API. It is based on Node.js.

## Introduction

Most development of web application involves a frontend programmer and a backend developer, sometime a Database Administrator. Most backend development often consists of creating simple CRUD access to the database, and for that most programmer will use an ORM. One of the main feature is this abstraction of the SQL language that allows you to manipulate row easily and change database like you change configuration.

However this bring an important problem, you cannot use your database to its fullest because the ORM abstraction is based on a common denominator of all the databases it supports, and you have to learn the ORM documentation. Besides you actually never change database. In fact this should be the last thing you change in your application, as it would require a major migration and code refactoring (even with an ORM!).

### Goals

* Bring PostgreSQL powerfulness directly to the Frontend developer through the REST paradigm.
* Allow maximum freedom of development and design for the database programmer.
