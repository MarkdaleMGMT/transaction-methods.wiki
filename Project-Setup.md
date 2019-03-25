
This document is a detailed walk-through of running the application on a new DigitalOcean Droplet (Linux distribution) provisioned with MySQL and phpMyAdmin.
# Project Setup

##  1. Connect to your remote instance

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

**Ensure that phpMyAdmin installation is free of any errors.**

This step prevents a common error that occurs where phpMyAdmin throws a lot errors about implementing Countable despite not having to/already have had implemented it.

 Type the following command an hit enter:

```text
sudo sed -i "s/|\s*\((count(\$analyzed_sql_results\['select_expr'\]\)/| (\1)/g" /usr/share/phpmyadmin/libraries/sql.lib.php
```

You should see an empty prompt after the command is executed, indicating that the execution was successful

## 2. Prerequisites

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



{% hint style="success" %}
 At this point you have all the required packages installed on your instance
{% endhint %}

## 3. Configure Database

#### 3.1 Schema Configuration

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
```

```text
Query OK, 1 row affected (0.00 sec)
```

Switch to the **live** database.

```text
mysql> USE live;
```

```text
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

#### 3.2 Grant Application Access to live Database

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

#### 3.3 Application Configuration

Configure the above database credentials in the node application by changing the variable database\_pass in index.js. Replace &lt;ip\_address&gt; with ip address of your server and &lt;db\_password&gt; with the password configured in the above section.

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

## 4. Architecture
![image](https://user-images.githubusercontent.com/8964380/52172435-f7c64d00-273c-11e9-8337-a92495ad6b07.png)


The application will have a single web-based interface which is connected to two back-end servers \(NodeJS\):

1. Front-end Server

* this contains all APIs required by the user interface \(e.g. authentication, signing up, etc ...\)
* running on port 3001

2. Core back-end server: 

* this contains all transaction related APIs \(transaction methods, getting trial balance,etc \)
* running on port 3000

These two servers will communicate with a single MySQL database 

## 5. Run Project Backend

Create 2 directories in your home directory, one for core server  and the other for front-end server code base

```text
cd ~
mkdir frontend-server
mkdir core-server
```

### 5.1 Setup Core Server

Navigate to the **core-server** directory and download the source code. The `master` branch contains the stable code for core server

```
cd core-server
git clone https://github.com/MarkdaleMGMT/transaction-methods.git .
git checkout master
```

Ensure that the server is configured to run on port 3000, this can be verified by looking at the port variable in server.js file

```
//server.js
const port = 3000 // port
```

Install project-related dependencies

```text
npm install
```
Ensure database is up to data. Follow [instructions here](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Updating-Database-Schema)

Rename the sample-ecosystem.config.js to ecosystem.config.js. 

```text
mv sample-ecosystem.config.js ecosystem.config.js
```
Edit the file and replace <server_ip>, <db_username>, <db_password> and <db_name> with their corresponding values. Save and close once finished.

```text
nano ecosystem.config.js
```

Start the node server using pm2

```text
pm2 start ecosystem.config.js
```

View the logs for the core server

```text
pm2 log server
```

Sample output. The server is running on port 3000

![image](https://user-images.githubusercontent.com/8964380/52172063-dc0b7880-2735-11e9-96f5-8bbcdf0d1fca.png)

### 5.2 Setup Front-end Server

Navigate to the **frontend-server** directory and download the source code. The `frontend_apis` branch creates the stable code for front-end server

```
cd frontend-server
git clone https://github.com/MarkdaleMGMT/transaction-methods.git .
git checkout frontend_apis
```

Install project-related dependencies

```text
npm install
```

Start the node server using pm2

```text
mv server.js frontend_server.js
pm2 start frontend_server.js
```

Ensure that the server is configured to run on port 3001, this can be verified by looking at the port variable in frontend_server.js file

```
//frontend_server.js
const port = 3001 // port
```

View the logs for the front-end server

```text
pm2 log frontend_server
```

Sample output. The front-end server is running on port 3001

![image](https://user-images.githubusercontent.com/8964380/52172049-a5356280-2735-11e9-86e6-8db89b814537.png)

To view the status of the running servers type the following command 

```text
pm2 status
```

You will see an output similar to the screenshot below, which indicates that **frontend\_server** with **ID** **0** and **server** \(core server\) with **ID 1** is **online**. We will need this id to interact with the deployment.

![image](https://user-images.githubusercontent.com/8964380/52172084-51774900-2736-11e9-8f80-2709663fd4b0.png)

##  6. Configure NGINX and routing 

Follow the steps in the [https://github.com/MarkdaleMGMT/transaction-methods/wiki/NGINX-Setup](https://github.com/MarkdaleMGMT/transaction-methods/wiki/NGINX-Setup) to setup the nginx server and phpMyAdmin

Modify nginx configuration to allow routing of requests between to the core and front-end server

1. Update the default configuration file

```text
nano /etc/nginx/sites-available/default
```

2.  Navigate the cursor until it reaches the start of line that says `server{` and press **control + shift + 6**. It should say **\[Mark Set\]** at the bottom of the screen. Hold the down arrow until you have selected the entire file. Your screen should look like the one below

![image](https://user-images.githubusercontent.com/8964380/52172190-88e6f500-2738-11e9-81dc-11b66d1bf28a.png)

3. Delete the selected lines by pressing **Ctrl+ k.** Copy the below the configurations and paste it onto the file

```text
server {
        listen 80 default_server;
        listen [::]:80 default_server;
        # SSL configuration
        #...
        root /var/www/html;
        index index.php index.html index.htm index.nginx-debian.html;
        server_name 142.93.148.141;
        location / {
                proxy_pass http://localhost:3000;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection ’upgrade’;
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }
        location /frontend {
                proxy_pass http://localhost:3001;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection ’upgrade’;
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
        }
        location /dashboard {
                alias /var/www/markdale_frontend;
                try_files $uri $uri/ /index.html =404;
        }
        location /phpmyadmin {
        }
        location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        root /usr/share/;
        fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
        }
        location ~ \.(.+\.(jpg|jpeg|gif|css|png|js|ico|html|xml|txt))$ {
        root /usr/share/phpmyadmin;
        }
        location ~ /\.ht {
        deny all;
        }
}

```

4.  Test if the config file has the correct syntax

```text
sudo nginx -t
```

Which results in:

```text
root@phpmyadmin-ayesha:/etc/nginx/sites-available# sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

5. Restart the server 

```text
sudo service nginx restart
```

