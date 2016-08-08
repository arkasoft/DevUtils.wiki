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

```
create database testdb;
create user 'someuser'@'localhost' identified by 'password';
create user 'someuser'@'%' identified by 'password';
grant all on testdb.* to 'someuser' identified by 'password';
FLUSH PRIVILEGES;
```


# How to get the size of a database
```SQL
SELECT table_schema, Round(Sum(data_length + index_length) / 1024 / 1024, 1) "DB Size in MB" FROM   information_schema.tables GROUP  BY table_schema;
```