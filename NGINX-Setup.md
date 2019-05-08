## Reconfiguring Apache to NGINX

1. Connect via ssh into the remote instance if you haven't already from the previous step. 

>Note: See https://github.com/MarkdaleMGMT/transaction-methods/wiki/Connecting-to-a-remote-instance

2. Stop DigitalOcean droplet's default Apache setup from running with following command in your terminal:
```
sudo service apache2 stop
```
Your terminal should look like:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo service apache2 stop
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~#
```
> Note: phpmyadmin-s-1vcpu-1gb-tor1-01 will be the name of your server instead.

3. Enter the following commands one at a time:
```
sudo apt-get update
sudo apt-get install nginx
```
Your terminal should look similar to this

```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo apt-get update
Get:1 http://security.ubuntu.com/ubuntu bionic-security InRelease [83.2 kB]
....
Fetched 1429 kB in 2s (943 kB/s)
Reading package lists... Done
```

```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo apt-get install nginx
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
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~#
```
4. When prompted to continue with installation, type Y and press enter to confirm installation.
```
Need to get 598 kB of archives.
After this operation, 2103 kB of additional disk space will be used.
Do you want to continue? [Y/n] Y
```
NGINX should now be installed and ready to be configured.

## Configuring NGINX
Editing the config file allows NGINX to proxy requests.

1. Copy and paste command into terminal and hit enter
```
sudo nano /etc/nginx/sites-available/default
```
You should see the following file:

<img src="https://user-images.githubusercontent.com/40908164/50379605-d8a3ae00-061b-11e9-82d2-bfe2e33fc490.png" width="600px" alt="image1">


Our actual default code looks like this:
```
server {
  listen 80 default_server;
  listen [::]:80 default_server;
  # SSL configuration
  #...
  root /var/www/html;
  # Add index.php to the list if you are using PHP
  index index.html index.htm index.nginx-debian.html;
  server_name _;
  location / {
  # First attempt to serve request as file, then
  # as directory, then fall back to displaying a 404.
  try_files $uri $uri/ =404;
  }
}
```
2. Copy the "New Server Code" below. If your familiar with using nano replace the default code with the "New Server Code",  save the config file and proceed to step 5. Otherwise, proceed to step 3.

New Server Code:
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
3. Scroll down or press the down arrow key until your cursor is at the line

```
server { 
```
4. Hold shift + tap page-down/down arrow key until the lines are highlighted as shown:

<img src="https://user-images.githubusercontent.com/40908164/50379628-a0509f80-061c-11e9-93c6-e3affcd705cc.png" width="600px" alt="image2">

5. Press ctrl + k to delete the highlighted code

<img src="https://user-images.githubusercontent.com/40908164/50379636-ca09c680-061c-11e9-80b1-80393f8128e3.png" width="600px" alt="image3">

6. Right click anywhere in your terminal screen to paste the "New Server Code".  

![image](https://user-images.githubusercontent.com/8964380/51957404-8d01d280-2419-11e9-9691-4f3d1c49d220.png)

7. Using the arrow key once again and move the cursor to the end of "server_name". Press delete key to erase the IP and replace "server_name 159.203.7.30;" with "server_name <ip_address>;" where <ip_address> is the same as your droplet's IP. Do NOT include the double quotes. 

8. Press ctrl + X to save the file. Enter Y when prompted to "Save Modified Buffer" and hit enter. Do NOT change the file name.

9. Test if the config file has the correct syntax:

```
sudo nginx -t
```
Output:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:/etc/php# sudo nginx -t
nginx: [warn] server name "http://159.203.7.30/" has suspicious symbols in /etc/nginx/sites-enabled/default:28
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
root@phpmyadmin-s-1vcpu-1gb-tor1-01:/etc/php#
```
>Note: You can ignore the warning of suspicious symbols.

10. Restart nginx
```
sudo service nginx restart
```
Output:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo service nginx restart
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~#
```

11. Confirm NGINX is running
```
sudo service nginx status
```
Ensure you see "Active: active (running)", similar to the output:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo service nginx status
nginx.service - A high performance web server and a reverse proxy server
Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
Active: active (running) since Fri 2018-12-21 20:00:17 UTC; 58min ago
....
```

12. Allow NGINX to access the firewall:
```
sudo ufw allow 'Nginx HTTP'
```
Output:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo ufw allow ’Nginx HTTP’
Rule added
Rule added (v6)
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~#
```
## Reconfiguring PHPMyAdmin
Now we want to reconfigure PHPMyadmin to NGINX

1. Remove PHPMyAdmin. Type Y and hit enter when prompted for confirmation.
```
sudo apt-get purge phpmyadmin
```
Output:

<img src="https://user-images.githubusercontent.com/40908164/50379678-d17d9f80-061d-11e9-8e22-f146caf3172a.png" width="600px" alt="image5">

2. Press enter when the cursor is highlighting "Yes". Using arrow keys to highlight "No" when prompted to remove the exisitng database.

This should bring you back to the terminal

3. Install phpmyadmin
```
sudo apt-get install phpmyadmin
```

4. Press Yes to configure database with dbconfig-common and input a password of your choice when prompted.

5. Leave boxes unchecked. Tab down to "ok" and hit enter
 
Now you should be brought back to the terminal again.

6. Create a link:
```
sudo ln -s /usr/share/phpmyadmin /var/www/html
```

Output:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo ln -s /usr/share/phpmyadmin /var/www/html
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~#
```

7. Install programs:
```
sudo apt-get install php-fpm php-mysql
```

8. Edit file:
```
sudo nano /etc/php/7.2/fpm/php.ini
```
>Note: The current version of php is 7.2 at the time of writing this guide.

9. Find **;cgi.fix_pathinfo=1** in **Paths and Directories** by using the search function. Press ctrl + w, copy **;cgi.fix_pathinfo=1**. Right click inside **Search: ** at the bottom of the page to paste what you have copied. Press enter to search. 

10. Change **;cgi.fix_pathinfo=1** to **cgi.fix_pathinfo=0**. Copy **cgi.fix_pathinfo=0**. double click on **;cgi.fix_pathinfo=1** and press ctrl + K to delete. Right on the same line you delete and press enter to fix spacing. Press ctrl + X to exit. Type "Y" to save as prompted. Do not change the filename.

Output:

<img src="https://user-images.githubusercontent.com/40908164/50379697-5f598a80-061e-11e9-98ad-9efcea21c767.png" width="600px" alt="image7">


11. In terminal, enter the following commands one at a time:
```
sudo systemctl restart php7.2-fpm
sudo systemctl restart nginx
```

Output:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:/etc/php# sudo systemctl restart php7.2-fpm
root@phpmyadmin-s-1vcpu-1gb-tor1-01:/etc/php# sudo systemctl restart nginx
root@phpmyadmin-s-1vcpu-1gb-tor1-01:/etc/php#
```

12. Remove a known bug in phpMyAdmin:
```
sudo sed -i "s/|\s*\((count(\$analyzed_sql_results\['select_expr'\]\)/| (\1)/g" /usr/share/phpmyadmin/libraries/sql.lib.php
```

Now you can try accessing phpMyAdmin with http://ipaddress/phpmyadmin on your web
browser, i.e http://<ip_address>/phpmyadmin/. Login with your phpMyAdmin username and password.


