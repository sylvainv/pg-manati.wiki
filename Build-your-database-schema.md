With Manati your database is where most of the logic is happening: validation, fetching data, authentication, etc. This is not as complicated as it sounds and Manati has built-in procedures to help you get started.

> This wiki assumes you have basic PostgreSQL knowledge and know what is a view, trigger, schema, table, etc.

## Manati utils installation

Manati is packaged with a utility schema that contains useful procedures that will be detailed below.
If you want to add those:

```
psql <your-dsn> < sql/utils.sql
```
This will create:

* a `manati_admin` user that you can use to create your database objects, or not. Up to you, it won't impact how Manati works. Don't use this user to connect the API to the database.
* a `manati_user` this is important if you use built-in authentication. Use this user to connect Manati to the database.
* a `manati_utils` schema. Will contain all the manati utils procedures and triggers.

Don't forget to change the user passwords.

## Creating a table in the public schema

```sql
CREATE TABLE users (
  id SERIAL,
  name VARCHAR
);
```

You can add automatically updated timestamps on the table.
```sql
SELECT manati_utils.init_timestamps('public.users');
```
This will add `updated_at` and `created_at` `TIMESTAMP WITH TIME ZONE`. They will be automatically updated during creation/update of a record and cannot be overridden.

The table will be available right away via the REST API upon creation. No need for extra code! You can add and remove data without delay.

If you create your table within another schema you can access the table using `GET /data/<your_schema>.<your_table>` or specify a `search_path` for the connecting user. Assuming you are using manati_user to connect.
```sql
ALTER ROLE manati_user SET search_path = your_schema;
```
You can use `GET /data/<your_table>`

## Create view to join data

It is not possible to create join queries with Manati. We prefer to use views that you can access like tables.
Let say we have a table of companies, and each user belong to a company.

```
CREATE TABLE public.companies (
  id SERIAL,
  name VARCHAR
);

ALTER TABLE public.users ADD COLUMN company_id REFERENCES public.users(id);
```

If we want to get users and their company names in one query, we must do a join. For this you can create a view.

```
CREATE VIEW users_companies AS SELECT u.id, u.name, c.name as company FROM users u JOIN companies c ON c.id = users.company_id;
```

Then you can query 

```
GET /data/users_companies
```
```json
[{"id": 1, "name":"John", "company": "Microsoft"}]
```

