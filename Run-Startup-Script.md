Running the startup script will create initial users in the database. We must first include the startup script in our script folder. You will need your droplet information from [Connecting to a remote instance] (https://github.com/MarkdaleMGMT/transaction-methods/wiki/Connecting-to-a-remote-instance).

1. Log into WinSCP. Enter ip_address for **Host name:**, your droplet **Username** and **Password** and click **Login**.  

![image](https://user-images.githubusercontent.com/8964380/52917832-dd07e280-32bd-11e9-8ac0-05e096b1e0b2.png)

2. In the left panel, navigate into your folder that contains **startup_script.sql**. In the right panel, navigate to the path:
```
/root/core-server/scripts/db_scripts
```

3. Drag and drop **startup_script.sql** from the left panel into the **db_scripts** folder in the right panel.

4. Open your terminal and verify that you are logged into you are instance inside the **core-server** directory.

```
root@multicurrency-sandbox:~# cd core-server
root@multicurrency-sandbox:~/core-server#
```

5. Enter the command below and press enter. Replace **<db_name>** with the name of your database ie. "live".

```
root@multicurrency-sandbox:~/core-server# mysql -u admin -p <db_name> < scripts/db_scripts/startup_script.sql
```

6.  Enter your phpMyAdmin password and press enter. Below shows successfully inputing the password and running the script.

```
Enter password: 
root@multicurrency-sandbox:~/core-server#
```

You may now verify the added users via phpmyadmin.