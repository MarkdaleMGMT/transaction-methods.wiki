Running the startup script will create initial users in the database.

1. Ensure you are inside the **core-server** directory. 

```
cd ~/core-server
```

Output:
```
root@your-server:~/core-server#
```


2. Enter the command below and enter your phpMyAdmin password when prompted.
```
mysql -u admin -p live < startup_script.sql
```

Output:
```
Enter password:
root@your-server:~/core-server#
```

You may now verify the added users via phpmyadmin.
