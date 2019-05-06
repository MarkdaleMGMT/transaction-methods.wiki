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
Now we have to edit our configuration file to allow NGINX to proxy requests, which is a bit
messy to edit.
First to start, we want to access the config file with the following command:
```
sudo nano /etc/nginx/sites-available/default
```
Then a text file should pop up in your terminal that looks like the following:
<img src="https://user-images.githubusercontent.com/40908164/50379605-d8a3ae00-061b-11e9-82d2-bfe2e33fc490.png" width="600px" alt="image1">

The lines that start with # are comments which we can ignore, thus, the entire file should
look like below at the moment without the comments:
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
We want the file to look like the following below (the method will be shown below):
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
Using your arrow keys press the down button (or use scroll), until your cursor
reaches the line that says server{ , below the chunk of comments at the top. Now press
**control + shift + 6**.

Now at the bottom of the screen, it should say **[Mark Set]**.

Now scroll down, or press the down arrow key, and you should see the lines being highlighted
as you scroll down.
Then, scroll all the way to the bottom of the file, and it should look like this:

<img src="https://user-images.githubusercontent.com/40908164/50379628-a0509f80-061c-11e9-93c6-e3affcd705cc.png" width="600px" alt="image2">

Now press **control + k**, and everything should delete leaving you with the following below:

<img src="https://user-images.githubusercontent.com/40908164/50379636-ca09c680-061c-11e9-80b1-80393f8128e3.png" width="600px" alt="image3">

Then copy and paste the above code of what we want the file to look like into the terminal.

![image](https://user-images.githubusercontent.com/8964380/51957404-8d01d280-2419-11e9-9691-4f3d1c49d220.png)



The formatting of the copy and pasted text does not matter.
> Note: Replace the 159.203.7.30; next to server_name with the ip address of the
server, so it should look like: server_name ipaddress; Remember to add the ; symbol
at the end!

We do this by using the arrow keys to go down to the line that says server_name.
Then use the right arrow to reach the end of the line and press backspace/delete and type
in ipaddress;

To save the file press **control + x**, which should show a prompt at the bottom saying Save
modified buffer?, then press Y, and hit enter when asked for the file name. Do not save it as
a different file, we want to overwrite the existing one.

Now your screen should be back in the terminal, so now enter the following command to
test if the file config has the correct syntax:
```
sudo nginx -t
```
Which results in:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:/etc/php# sudo nginx -t
nginx: [warn] server name "http://159.203.7.30/" has suspicious symbols in /etc/nginx/sites-enabled/default:28
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
root@phpmyadmin-s-1vcpu-1gb-tor1-01:/etc/php#
```
You can ignore the warning of suspicious symbols.
Now enter the following:
```
sudo service nginx restart
```
Which should result in this:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo service nginx restart
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~#
```
To confirm NGINX is running, enter the following:
```
sudo service nginx status
```
Which should show this:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo service nginx status
nginx.service - A high performance web server and a reverse proxy server
Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
Active: active (running) since Fri 2018-12-21 20:00:17 UTC; 58min ago
....
```
Make sure that it says Active: active (running).
Now enter the following the allow NGINX to access the firewall:
```
sudo ufw allow 'Nginx HTTP'
```
Which you shows:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo ufw allow ’Nginx HTTP’
Rule added
Rule added (v6)
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~#
```
## Reconfiguring PHPMyAdmin
Now we want to reconfigure PHPMyadmin to NGINX, so lets first remove PHPMyAdmin:
```
sudo apt-get purge phpmyadmin
```
And type Y and enter when prompted for a confirmation.
Now a purple screen should appear like the following:

<img src="https://user-images.githubusercontent.com/40908164/50379678-d17d9f80-061d-11e9-8e22-f146caf3172a.png" width="600px" alt="image5">

Press enter when the cursor is highlighting **Yes**.
Then using arrow keys, make the cursor highlight **No** when prompted for removing the existing
database.

Now you should be brought back to the terminal and then you need to enter the following:
```
sudo apt-get install phpmyadmin
```

Now you should be prompted back to the purple screen, and press enter on Yes to configure
database with dbconfig-common.

Then it should ask you for a MySQL password, so type in whatever password you want.

Then it should ask which web server to run on, apache or lighttpd. Since we want NGINX,
press tab and the highlighted cursor should be on Ok and then hit enter.
Now you should be brought back to the terminal again.
Enter the following command:
```
sudo ln -s /usr/share/phpmyadmin /var/www/html
```
So your terminal looks like the following:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~# sudo ln -s /usr/share/phpmyadmin /var/www/html
root@phpmyadmin-s-1vcpu-1gb-tor1-01:~#
```
Then enter:
```
sudo apt-get install php-fpm php-mysql
```
Then enter:
```
sudo nano /etc/php/7.2/fpm/php.ini
```
> The current version of php is 7.2 at the time of writing this guide.

Similar to before, a text editor will appear, then scroll down until you see Paths and Directories
as shown:

<img src="https://user-images.githubusercontent.com/40908164/50379695-3c2edb00-061e-11e9-9e39-d9a91bc7b9c9.png" width="600px" alt="image6">

Then change the line that says **;cgi.fix pathinfo=1** to **cgi.fix pathinfo=0**, _removing_ the ; symbol.
So it should look like this, where the cursor is:

<img src="https://user-images.githubusercontent.com/40908164/50379697-5f598a80-061e-11e9-98ad-9efcea21c767.png" width="600px" alt="image7">

Then press **control + x**, then press Y, then press enter, as we did before with the other text file.

Now being brought back to the terminal, enter the following commands one at a time:
```
sudo systemctl restart php7.2-fpm
sudo systemctl restart nginx
```
so your terminal looks like:
```
root@phpmyadmin-s-1vcpu-1gb-tor1-01:/etc/php# sudo systemctl restart php7.2-fpm
root@phpmyadmin-s-1vcpu-1gb-tor1-01:/etc/php# sudo systemctl restart nginx
root@phpmyadmin-s-1vcpu-1gb-tor1-01:/etc/php#
```

Finally enter the following command. This removes a known bug in phpMyAdmin:
```
sudo sed -i "s/|\s*\((count(\$analyzed_sql_results\['select_expr'\]\)/| (\1)/g" /usr/share/phpmyadmin/libraries/sql.lib.php
```

Now you can try accessing phpMyAdmin with http://ipaddress/phpmyadmin on your web
browser, i.e http://159.203.7.30/phpmyadmin/. And login with your username and password.
> There has been reports that after reconfiguring phpMyAdmin, despite not selecting to delete the database,it still was wiped thus if it doesn’t show up on phpMyAdmin, i.e the dev or live database, then
refer to the previous guide User Guide and start from section 2.

