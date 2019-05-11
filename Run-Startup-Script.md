Running the startup script will create initialusers in the database.

1. Verify that your logged into your instance and inside the **core-server** directory.

```
root@multicurrency-sandbox:~# cd core-server
root@multicurrency-sandbox:~/core-server#
```

2. Enter the command below and press enter. Replace **<db_name>** with the name of your database ie. "live".

```
root@multicurrency-sandbox:~/core-server# mysql -u admin -p <db_name> < scripts/db_scripts/startup_script.sql
```

3.  Enter your phpMyAdmin password and press enter. Below shows successfully inputing the password and running the script.

```
Enter password: 
root@multicurrency-sandbox:~/core-server#
```

You may now verify the added users via phpmyadmin.