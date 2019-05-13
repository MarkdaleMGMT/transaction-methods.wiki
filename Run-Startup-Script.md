Running the startup script will create initial users in the database.

1. Open your terminal and verify that you are logged into you are instance inside the **core-server** directory. If you are not inside **core-server** directory, enter the command below:

```
root@multicurrency-sandbox:~# cd core-server
root@multicurrency-sandbox:~/core-server#
```

2. Enter the command below and press enter. Replace **<db_name>** with the name of your database ie. "live".

```
root@multicurrency-sandbox:~/core-server# mysql -u admin -p <db_name> < startup_script.sql
```

3.  Enter your phpMyAdmin password and press enter. Below shows successfully inputting the password and running the script.

```
Enter password: 
root@multicurrency-sandbox:~/core-server#
```

You may now verify the added users via phpmyadmin.