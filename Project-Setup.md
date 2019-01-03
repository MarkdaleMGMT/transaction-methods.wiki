
This document is a detailed walk-through of running the application on a new DigitalOcean Droplet (Linux distribution) provisioned with MySQL and phpMyAdmin.
## Connecting to your remote instance

From the command line, ssh into the remote instance, replace **&lt;ip\_address&gt;** with the IP of your server

```text
ssh root@<ip address>
```

You will see the following welcome message. From this message **save the phpMyAdmin login credentials**

```text
Welcome to Ubuntu 18.04.1 LTS (GNU/Linux 4.15.0-38-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Wed Dec 12 15:06:24 UTC 2018

  System load:  0.0               Processes:           111
  Usage of /:   9.0% of 24.06GB   Users logged in:     0
  Memory usage: 48%               IP address for eth0: <server_ip_address>
  Swap usage:   0%

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

 * Canonical Livepatch is available for installation.
   - Reduce system reboots and improve kernel security. Activate at:
     https://ubuntu.com/livepatch

63 packages can be updated.
0 updates are security updates.


*** System restart required ***
********************************************************************************

Welcome to DigitalOcean's One-Click MySQL/phpMyAdmin Droplet.
To keep this Droplet secure, the UFW firewall is enabled.
All ports are BLOCKED except 22 (SSH), 80 (HTTP), 443 (HTTPS), and 3306 (MySQL).

In a web browser, you can view:
 * The MySQL/phpMyAdmin One-Click Quickstart guide: http://do.co/mysql1804#start
 * phpMyAdmin: http://<server_ip_address>/phpmyadmin
    Username: admin
    Password: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

On the server:
 * The MySQL root password is saved in /root/.digitalocean_password
 * Certbot is preinstalled. Run it to configure HTTPS.

For help and more information, visit http://do.co/mysql1804

```

Credentials to login into phpMyAdmin

```text
In a web browser, you can view:
 * The MySQL/phpMyAdmin One-Click Quickstart guide: http://do.co/mysql1804#start
 * phpMyAdmin: http://<server_ip_address>/phpmyadmin
    Username: <user_name>
    Password: <php_my_admin_password>

```


Credentials to login into phpMyAdmin

```text
In a web browser, you can view:
 * The MySQL/phpMyAdmin One-Click Quickstart guide: http://do.co/mysql1804#start
 * phpMyAdmin: http://142.93.148.141/phpmyadmin
    Username: admin
    Password: <php_my_admin_password>
```

**Ensure that phpMyAdmin installation is free of any errors.**

This step prevents a common error that occurs where phpMyAdmin throws a lot errors about implementing Countable despite not having to/already have had implemented it.

 Type the following command an hit enter:

```text
sudo sed -i "s/|\s*\((count(\$analyzed_sql_results\['select_expr'\]\)/| (\1)/g" /usr/share/phpmyadmin/libraries/sql.lib.php
```

You should see an empty prompt after the command is executed, indicating that the execution was successful

## Prerequisites

To be able to run the project we need node, npm and git to be installed on the server. If you already have these packages, you may skip this section. 

**Login to the server via ssh and update the packages using the following command:** 

```
apt-get update
```

**Install nodeJS , npm and git**

```text
apt-get install nodejs npm git
```

**Confirm installation by entering the following commands**

```text
node -v
npm -v
git --version
```

Sample output:

```text
root@phpmyadmin-ayesha:~# node -v
v8.10.0
root@phpmyadmin-ayesha:~# npm -v
3.5.2
root@phpmyadmin-ayesha:~# git --version
git version 2.17.1
```

**Install pm2 which is a process management tool for node**

```text
npm install pm2@latest -g
```

**Verify the installation**

```text
pm2 --version
```

Sample Output:

```text
root@phpmyadmin-ayesha:~# pm2 --version
3.2.3
```



> At this point you have all the required packages installed on your instance


## Download Source Code

Navigate to the directory &lt;path/to/project&gt; where you want to download the project code and then type the following command to fetch the code: 

```
git clone https://github.com/MarkdaleMGMT/transaction-methods.git
```

## Configure Project

### Configure Port and Firewall Access

You can configure the code by changing the value of port variable in server.js

```javascript
//server.js
const port = 3000 // port
```

In this case, the application is configured to run on port 3000. To access the application, we need to allow traffic on this port if you have not previously done so.

View firewall rules 

```bash
sudo ufw status verbose
```

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip
To                         Action      From
--                         ------      ----
22/tcp                     LIMIT IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
3306                       ALLOW IN    Anywhere
22/tcp (v6)                LIMIT IN    Anywhere (v6)
443/tcp (v6)               ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
3306 (v6)                  ALLOW IN    Anywhere (v6)

```

Allow access on port. Replace &lt;**port\_number&gt;** with the port you configured

```text
sudo ufw allow <port_number>
```

Verify that the rule has been added

```text
sudo ufw status verbose
```

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     LIMIT IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
3306                       ALLOW IN    Anywhere
3000/tcp                   ALLOW IN    Anywhere
22/tcp (v6)                LIMIT IN    Anywhere (v6)
443/tcp (v6)               ALLOW IN    Anywhere (v6)
80/tcp (v6)                ALLOW IN    Anywhere (v6)
3306 (v6)                  ALLOW IN    Anywhere (v6)
3000/tcp (v6)              ALLOW IN    Anywhere (v6)

```

### Configure Database

#### Schema Configuration

From the terminal, log in to the database using the following command

```text
mysql
```

```text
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

Create a database called **live**:

```text
mysql> CREATE DATABASE live;
Query OK, 1 row affected (0.00 sec)
```

Switch to the **live** database.

```text
mysql> USE live;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
```

All commands from here on forth will be performed on the **live** database. 

Create the **user** table:

```text
mysql> CREATE TABLE user(id INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY, username VARCHAR(30) NOT NULL, password VARCHAR(30) NOT NULL, level SMALLINT(2) NOT NULL, clam_balance DECIMAL(20,8) NOT NULL, last_login TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP, email_verify_key VARCHAR(100) NOT NULL, email_verify_flag BOOL DEFAULT FALSE);
```

```text
Query OK, 0 rows affected (0.01 sec)
```

Verify creation of **user** table

```text
mysql> SHOW COLUMNS FROM user;
```

```text
+-------------------+-----------------+------+-----+-------------------+----------------+
| Field             | Type            | Null | Key | Default           | Extra          |
+-------------------+-----------------+------+-----+-------------------+----------------+
| id                | int(6) unsigned | NO   | PRI | NULL              | auto_increment |
| username          | varchar(30)     | NO   |     | NULL              |                |
| password          | varchar(30)     | NO   |     | NULL              |                |
| level             | smallint(2)     | NO   |     | NULL              |                |
| clam_balance      | decimal(20,8)   | NO   |     | NULL              |                |
| last_login        | timestamp       | NO   |     | CURRENT_TIMESTAMP |                |
| email_verify_key  | varchar(100)    | NO   |     | NULL              |                |
| email_verify_flag | tinyint(1)      | YES  |     | 0                 |                |
+-------------------+-----------------+------+-----+-------------------+----------------+
8 rows in set (0.00 sec)

```

Create **transaction** table

```text
mysql> CREATE TABLE transaction(id INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY, username VARCHAR(30) NOT NULL, credit_debit VARCHAR(10) NOT NULL, amount DECIMAL(20,8) NOT NULL, created_by VARCHAR(30) NOT NULL, time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP, transaction_type VARCHAR(50) NOT NULL, memo VARCHAR(500));
```

```text
Query OK, 0 rows affected (0.01 sec)
```

Similarly, verify the creation of **transaction** table

```text
mysql> SHOW COLUMNS FROM transaction;
```

Create **control** table

```text
mysql> CREATE TABLE control(clam_miner_rake decimal(5,2) NOT NULL);
```

```text
Query OK, 0 rows affected (0.01 sec)
```

Verify the creation of the **control** table

```text
mysql> SHOW COLUMNS FROM control;
```

```text
+-----------------+--------------+------+-----+---------+-------+
| Field           | Type         | Null | Key | Default | Extra |
+-----------------+--------------+------+-----+---------+-------+
| clam_miner_rake | decimal(5,2) | NO   |     | NULL    |       |
+-----------------+--------------+------+-----+---------+-------+
1 row in set (0.00 sec)

```

#### Grant Application Access to live Database

Create a user that allows the nodejs server which is restricted access to only the **live** database. 

> It is good security practice to create a separate user for the application, rather than using the **root** user. The new user will only be able to modify **live** database

Create a user called **app** which can connect from **any IP** \(denoted by %\) with the password **&lt;db\_password&gt;.** Replace the **&lt;db\_password&gt;** with a password of your choice.

```text
mysql> CREATE USER 'app'@'%' IDENTIFIED WITH mysql_native_password AS '<db_password>';
```

```text
Query OK, 0 rows affected (0.00 sec)
```

Grant access to the app user to perform all operations on the **live** database

```text
GRANT ALL PRIVILEGES ON `live`.* TO 'app'@'%';
```

#### Application Configuration

Configure the above database credentials in the node application by changing the variable database\_pass in server.js. Replace &lt;ip\_address&gt; with ip address of your server and &lt;db\_password&gt; with the password configured in the above section.

```javascript
// development database credentials
const database_pass = {
    host: '<ip_address>',
    user: 'app',
    password: '<db_password>',
    database: 'live',
    multipleStatements: true
}

```

## Run the Application

Switch to the project directory. Replace path to project with the directory where you have placed the project code

```text
cd <path/to/project>
cd transaction-methods
```

**Install project-related dependencies**

```text
npm install
```

Start the node server using pm2

```text
pm2 start server.js
```

Get the application ID from pm2 and verify that the application is running 

```text
pm2 status
```

You will see an output similar to the screenshot below, which indicates that application **server** with ID **0** is **online**. We will need this id to interact with the deployment.

![image](https://user-images.githubusercontent.com/8964380/49983611-c2b62f00-ff31-11e8-88d0-f6e38f362c64.png)


View the logs for the application

```text
pm2 log 0
```

Sample output

![image 2](https://user-images.githubusercontent.com/8964380/49983692-41ab6780-ff32-11e8-91fc-b9430221a942.png)


> The server is now up and running. You can proceed with interacting with the application APIs





 

