## Reconfiguring Apache to NGINX

All of the NGINX Setup should be done in the **core-server** directory
```
cd ~/core-server
```

1. Stop DigitalOcean droplet's default Apache setup from running with following command in your terminal:
```
sudo service apache2 stop
```
Your terminal should look like:
```
root@your-server:~/core-server# sudo service apache2 stop
root@your-server:~/core-server#
```

2. Enter the following commands one at a time:
```
sudo apt-get update
sudo apt-get install nginx
```
Your terminal should look similar to this

```
root@your-server:~/core-server# sudo apt-get update
Get:1 http://security.ubuntu.com/ubuntu bionic-security InRelease [83.2 kB]
....
Fetched 1429 kB in 2s (943 kB/s)
Reading package lists... Done
```

```
root@your-server:~/core-server# sudo apt-get install nginx
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following packages were automatically installed and are no longer required:
linux-headers-4.15.0-39 linux-headers-4.15.0-39-generic linux-image-4.15.0-39-generic
linux-modules-4.15.0-39-generic
....
....
....
Processing triggers for ureadahead (0.100.0-20) ...
Processing triggers for ufw (0.35-5) ...
root@your-server:~/core-server#
```
3. When prompted to continue with installation, type Y and press enter to confirm installation.
```
Need to get 598 kB of archives.
After this operation, 2103 kB of additional disk space will be used.
Do you want to continue? [Y/n] Y
```
NGINX should now be installed and ready to be configured.

## Configuring NGINX
Editing the config file allows NGINX to proxy requests.

1. Copy and paste command into terminal and hit enter. Enter your ip address when prompted.
```
./nginx_config_script.sh 
```

Output:
```
Enter ip address: 
```

2. Check the file to make sure you see your ip address is beside **server name**.

```
sudo nano /etc/nginx/sites-available/default
```

Output:
```
server {
        listen 80 default_server;
        listen [::]:80 default_server;
        # SSL configuration
        #...
        root /var/www/html;
        index index.php index.html index.htm index.nginx-debian.html;
        server_name 159.203.7.30;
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
Enter ctrl + x to exit the file.

3. Test if the config file has the correct syntax:

```
sudo nginx -t
```
Output:
```
root@your-server:~/core-server# sudo nginx -t
nginx: [warn] server name "http://159.203.7.30/" has suspicious symbols in /etc/nginx/sites-enabled/default:28
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
root@your-server:~/core-server#
```
>Note: You can ignore the warning of suspicious symbols.

4. Restart nginx
```
sudo service nginx restart
```
Output:
```
root@your-server:~/core-server# sudo service nginx restart
root@your-server:~/core-server#
```

5. Confirm NGINX is running
```
sudo service nginx status
```
Ensure you see "Active: active (running)", similar to the output:
```
root@your-server:~/core-server# sudo service nginx status
nginx.service - A high performance web server and a reverse proxy server
Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
Active: active (running) since Fri 2018-12-21 20:00:17 UTC; 58min ago
....
```

6. Allow NGINX to access the firewall:
```
sudo ufw allow 'Nginx HTTP'
```
Output:
```
root@your-server:~/core-server# sudo ufw allow ’Nginx HTTP’
Rule added
Rule added (v6)
root@your-server:~/core-server#
```
## Reconfiguring PHPMyAdmin
Now we want to reconfigure PHPMyadmin to NGINX

1. Remove PHPMyAdmin. Type Y and hit enter when prompted for confirmation.
```
sudo apt-get purge phpmyadmin
```
Output:

<img src="https://user-images.githubusercontent.com/40908164/50379678-d17d9f80-061d-11e9-8e22-f146caf3172a.png" width="600px" alt="image5">

2. Press enter when the cursor is highlighting "Yes". 

Output:
<img src="https://user-images.githubusercontent.com/41525363/58059628-c763bc80-7b3b-11e9-981b-944165346221.JPG">


3. Press tab to highlight "No" and hit enter remove the existing database.

This should bring you back to the terminal

4. Install phpmyadmin
```
sudo apt-get install phpmyadmin
```

Output:

<img src="https://user-images.githubusercontent.com/41525363/58061020-3cd28b80-7b42-11e9-83b3-d00b21369466.JPG">

5. Press 'Yes' to configure database with dbconfig-common and input a password of your choice when prompted.

Output:


<img src="https://user-images.githubusercontent.com/41525363/58059744-41944100-7b3c-11e9-92f0-e4be8020d70c.JPG">

5. Tab down to 'ok', leave boxes unchecked and hit enter
 
Now you should back into the terminal

6. Create a link:
```
sudo ln -s /usr/share/phpmyadmin /var/www/html
```

Output:
```
root@your-server:~/core-server# sudo ln -s /usr/share/phpmyadmin /var/www/html
root@your-server:~/core-server#
```

7. Install programs with the command. Enter 'Y' and press enter to continue.
```
sudo apt-get install php-fpm php-mysql
```

8. Run command below to edit the file:
```
./php_config_script.sh
```

9. In terminal, enter the following commands one at a time:
```
sudo systemctl restart php7.2-fpm
sudo systemctl restart nginx
```

Output:
```
root@your-server:~/core-server# sudo systemctl restart php7.2-fpm
root@your-server:~/core-server# sudo systemctl restart nginx
root@your-server:~/core-server#
```

10. Remove a known bug in phpMyAdmin:
```
sudo sed -i "s/|\s*\((count(\$analyzed_sql_results\['select_expr'\]\)/| (\1)/g" /usr/share/phpmyadmin/libraries/sql.lib.php
```

Now you can try accessing phpMyAdmin with http://ipaddress/phpmyadmin on your web
browser, i.e http://<ip_address>/phpmyadmin/. Login with your phpMyAdmin username and password.

Step 6: [Run Startup Script](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Run-Startup-Script)
