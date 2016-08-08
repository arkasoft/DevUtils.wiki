# How to get the size of a database
```SQL
SELECT table_schema, Round(Sum(data_length + index_length) / 1024 / 1024, 1) "DB Size in MB" FROM   information_schema.tables GROUP  BY table_schema;
```