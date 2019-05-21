## Configure Database

1. Setup a Blank Schema by entering command below to log into MySql

```
mysql
```

Output:

```
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 2299
Server version: 5.7.24-0ubuntu0.18.04.1 (Ubuntu)

Copyright (c) 2000, 2018, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql>

```

> In this section you will see the command, followed by the terminal output  
> Note: Every MySQL command must end with a ;

2. Create a database called **live**:

```
mysql> CREATE DATABASE live;
```

Output:
```
Query OK, 1 row affected (0.00 sec)
```

3. Switch to the **live** database.

```
mysql> USE live;
```

Output:
```
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
```

# Grant Application Access to live Database

Create a user that allows the nodejs server which is restricted access to only the **live** database. 

>Note: It is good security practice to create a separate user for the application, rather than using the **root** user. The new user will only be able to modify **live** database

1. Create a user called **app** which can connect from **any IP** \(denoted by %\) with the password **&lt;db\_password&gt;.** Replace the **&lt;db\_password&gt;** with a password of your choice.

```
mysql> CREATE USER 'app'@'%' IDENTIFIED WITH mysql_native_password BY '<db_password>';
```

Output:
```
Query OK, 0 rows affected (0.00 sec)
```

2. Grant access to the app user to perform all operations on the **live** database

```
GRANT ALL PRIVILEGES ON `live`.* TO 'app'@'%';
```

3. Exit mysql 

```
mysql> exit;
```
At this point, we have created an empty database called **live** and granted all privileges on it to user **app**.

>Note: **app** user is created for application (server) to access the database and hence it's privilege is restricted to the live database. 
For other database manipulation (import, export, creating new schemas, etc... ), use the **admin** user.

Step 4: [Setup core back end and front end servers](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Setup-core-back-end-and-front-end-servers/=)
