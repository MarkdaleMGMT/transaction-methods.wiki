To connect to a remote instance of a server you will need the following:

* Server IP address
* Username & Password
* SSH Client - https://www.howtogeek.com/336775/how-to-enable-and-use-windows-10s-built-in-ssh-commands/

1. Open your terminal or by pressing keyboard shortcut - Windows Key + X then A.

2. Connect via ssh into the remote instance by entering the following command in your terminal/command line. 

```
ssh root@<ip_address>
```
> Note: Replace <ip_address> with the IP number of your server ie. ssh root@130.130.130.22

You will see the following welcome message. 
```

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

Credentials to login into phpMyAdmin

In a web browser, you can view:
 * The MySQL/phpMyAdmin One-Click Quickstart guide: http://do.co/mysql1804#start
 * phpMyAdmin: http://<server_ip_address>/phpmyadmin
    Username: <user_name>
    Password: <php_my_admin_password>
```
3. Save the phpMyAdmin credentials found at the bottom of the message to notepad.

```
Credentials to login into phpMyAdmin

In a web browser, you can view:
 * The MySQL/phpMyAdmin One-Click Quickstart guide: http://do.co/mysql1804#start
 * phpMyAdmin: http://<server_ip_address>/phpmyadmin
    Username: <user_name>
    Password: <php_my_admin_password>
```


Ensure that phpMyAdmin installation is free of any errors. This prevents a common error that occurs where phpMyAdmin throws a lot of errors about implementing Countable despite not having to/already have had implemented it.

4. Copy and paste the following command and hit enter:

```
your-remote-instance:~#: sudo sed -i "s/|\s*\((count(\$analyzed_sql_results\['select_expr'\]\)/| (\1)/g" /usr/share/phpmyadmin/libraries/sql.lib.php
```

You should see an empty prompt after the command is executed, indicating that the execution was successful.
```
your-remote-instance:~#:
```

Step 2: [Install dependencies](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Install-dependencies)