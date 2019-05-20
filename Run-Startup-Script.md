Running the startup script will create initial users in the database.

1. verify that you are logged into you are instance inside the **core-server** directory. If you are not inside **core-server** directory, enter the command below:

```
cd core-server
```

Output:
```
root@multicurrency-sandbox:~/core-server#
```


2. Enter the command below and enter your phpMyAdmin password when prompted.
```
mysql -u admin -p live < startup_script.sql
```

You may now verify the added users via phpmyadmin.

Step 4: [Setup core back-end and front-end servers](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Setup-core-back-end-and-front-end-servers)