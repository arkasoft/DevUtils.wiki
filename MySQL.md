# Install steps on Linux

1. To check your hostname run:

```
hostname
hostname -f
```

2. Update your system:

```
sudo yum update
```

3. Install MySQL and tell it which runlevels to start on:

```
sudo yum install mysql-server
sudo /sbin/chkconfig --levels 235 mysqld on
```

4. Then to start the MySQL server:

```
sudo service mysqld start
```

5. Harden MySQL Server
Run the mysql_secure_installation script to address several security concerns in a default MySQL installation.

```
sudo mysql_secure_installation
```

6. Login as root

```
mysql -u root -p
```

7. Create a new user and database
You will need to create a database and users etc.

```SQL
create database testdb;
create user 'someuser'@'localhost' identified by 'password';
create user 'someuser'@'%' identified by 'password';
grant all on testdb.* to 'someuser' identified by 'password';
FLUSH PRIVILEGES;
```

# How to get the size of a database
```SQL
SELECT 
     table_schema, 
     Round(Sum(data_length + index_length) / 1024 / 1024, 1) "DB Size in MB" 
FROM   
     information_schema.tables 
GROUP BY 
     table_schema;
```

# How to measure the size of tables
```SQL
SELECT
    table_name AS TableName, 
    round (((data_length + index_length) / 1024 / 1024), 2) SizeMB
FROM 
    information_schema.TABLES 
WHERE 
    table_schema = "YOUR_DATABASE_NAME_GOES_HERE" 
order by 
    SizeMB Desc
```

# List Running jobs with their query
```SQL
SELECT * FROM INFORMATION_SCHEMA.PROCESSLIST;  
```

# List Tables without a primary key in a database
```SQL
select 
    t.table_schema,t.table_name,engine 
from 
    information_schema.tables t 
    inner join information_schema .columns c  
        on t.table_schema=c.table_schema and t.table_name=c.table_name 
where 
        t.table_schema="YOUR_DATABASE_NAME_GOES_HERE"
group by 
    t.table_schema,t.table_name   
having 
    sum(if(column_key in ('PRI','UNI'), 1,0)) =0;
```

# Slow Query log statements
## Enabling the MySQL slow query log

```SQL
SET GLOBAL slow_query_log = 'ON';
```

## Change long running query interval

```SQL
SET GLOBAL long_query_time = X;
```

## Set the Global Query log file path
```SQL
SET GLOBAL slow_query_log_file = '/path/filename';
```
## Print a union of all tables and their row count
Remove the last union before the execution 
```SQL
SELECT Concat('SELECT "', table_name, 
              '" AS table_name, COUNT(*) AS exact_row_count FROM `', 
       table_schema, 
              '`.`', table_name, '` UNION ') 
FROM   information_schema.tables 
WHERE  table_schema = 'rogers_eval'; 
```

## Dump a database and get only the schema and Routines

You use the `-d` option to get the structure or schema and `-R` to dump the routines.  This will add all the default values for `AUTO_INCREMENT` and to strip them out you can use `sed` as shown below.

```SQL
mysqldump -u root -d -R <DB-name-here> | sed -e 's/AUTO_INCREMENT=[[:digit:]]* //' > <sql-output-file.sql>
```

If you need to remove the `DEFINER` then pipe the results through the following:

```SHELL
sed -E 's/DEFINER=`[^`]+`@`[^`]+`//g'
```

##How do I rename a MySQL Database 
You can only renmae INNODB databases.  The process is strictly not a rename of the database but moving of the tables from one Schema to the other.

### Step 1:
Check that none of your tables have a trigger.  If they do you will need to make sure you copy and then delete this as the method here will not move the tables with the triggers across.  It is easier to copy the code of these triggers and delete the, migrate your schema and recreate the triggers in the new schema.

### Step 2:
Run the following query **BUT** before you do that replace ***NEW_SCHEMA_NAME*** and ***OLD_SCHEMA_NAME*** with the correct values for your rename scenario.

```SQL
SELECT 
	CONCAT('RENAME TABLE ',table_schema,'.', table_name, ' TO ','NEW_SCHEMA_NAME.', table_name,';') 
FROM 
	information_schema.TABLES 
WHERE 
	table_schema = 'OLD_SCHEMA_NAME';
```

Once you run this you will get an output that looks like this:

```SQL
RENAME TABLE old_schema_Name.cc_agent_metadata TO new_schema_Name.cc_agent_metadata;
RENAME TABLE old_schema_Name.cc_call_custom_metadata TO new_schema_Name.cc_call_custom_metadata;
...
```
### Step 3:
Now run the output of the previous query to migrate your tables into the new schema.

# List all active transactions
```SQL
SELECT now(),t.* FROM `information_schema`.`innodb_trx` t ORDER BY t.trx_started;
```

