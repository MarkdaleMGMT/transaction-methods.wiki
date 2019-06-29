
## 1. Install Required Software

1. Update your local apt package cache and then install **Postfix** (mail server) and **Mailutils** (utilities and daemons for processing emails).

```
sudo apt-get update
sudo apt-get install postfix mailutils
```

Output:
```
Need to get 6647 kB of archives.
After this operation, 31.2 MB of additional disk space will be used.
Do you want to continue? [Y/n]
```

2. Type 'y' and hit enter.

Output:

![image](https://user-images.githubusercontent.com/41525363/60387830-6f43a280-9a77-11e9-910f-eef6055480b0.png)

3. Press arrow down ↓ to select **Internet Site**, press tab ↹ to select **Ok** and press enter ⏎.

Output:

![image](https://user-images.githubusercontent.com/41525363/60388008-6bb11b00-9a79-11e9-8e5d-d47ad0c817dd.png)

4. Replace system mail name with your **server instance name** and then press enter ⏎.  A mail name corresponds to the domain that will be used to send/receive names. My server name is multicurrency-sandbox.

Sample Output:

```
...
...
Processing triggers for libc-bin (2.27-3ubuntu1) ...
Processing triggers for systemd (237-3ubuntu10.23) ...
Processing triggers for ureadahead (0.100.0-21) ...
Processing triggers for rsyslog (8.32.0-1ubuntu4) ...
Processing triggers for ufw (0.36-0ubuntu0.18.04.1) ...
Rules updated for profile 'Nginx HTTP'
Skipped reloading firewall
root@multicurrency-sandbox:~/core-server#
```

## 2. Configure Gmail Authentication

Create or modify a password file which will be used by Postfix to establish authentication with Gmail. Postfix configuration files reside in the directory **/etc/postfix**. 

1. Create or edit the password file:

```text
nano /etc/postfix/sasl_passwd
```

 2. Copy and paste the line below. Replace **username** and **password** with your gmail credentials. To save and exit press ctrl x, then 'y' and enter ⏎.

```text
[smtp.gmail.com]:587    username@gmail.com:password
```

3.  Your Gmail password is stored as plain text, so make the file accessible only by root:

```text
chmod 600 /etc/postfix/sasl_passwd
```

## 3. Configure Postfix

There are six parameters which must be set in the Postfix configuration file **main.cf**. The parameters are:

**relayhost**, which specifies the mail relay host and port number. The host name will be enclosed in brackets to specify that no MX lookup is required.  
**smtp\_use\_tls**, which enables \(or disables\) transport layer security.  
**smtp\_sasl\_auth\_enable**, which enables \(or disables\) SASL authentication.  
**smtp\_sasl\_security\_options**, which in the following configuration will be set to empty, to ensure that no Gmail-incompatible security options are used.  
**smtp\_sasl\_password\_maps**, which specifies the password file to use. This file will be compiled and hashed by **postmap** in a later step.  
**smtp\_tls\_CAfile**, which specifies the list of certificate authorities to use when verifying server identity.

1. Enter the commands one at a time:
```
cd /root/core-server
git pull
git checkout feature-multiple-currency
```

Output:
```
root@your-server:~# cd /root/core-server
root@your-server:~/core-server# git pull
Already up to date.
root@your-server:~/core-server# git checkout feature-multiple-currency
Already on 'feature-multiple-currency'
Your branch is up to date with 'origin/feature-multiple-currency'.
root@your-server:~/core-server#
```

2. Enable permissions and run mail server script. Enter commands one a time:
```
chmod u+x mail_server_config.sh
./mail_server_config.sh
```

Output:
```
root@your-server:~/core-server# chmod u+x mail_server_config.sh
root@your-server:~/core-server#
root@your-server:~/core-server# ./mail_server_config.sh
Configuration complete. Verify that the configuration is correct
root@your-server:~/core-server# 
```

3. To verify that your configuration file is correct enter the follow command below. Press ctrl x to exit.

```
nano /usr/share/postfix/main.cf
```

Output:
```text
# See /usr/share/postfix/main.cf.dist for a commented, more complete version


# Debian specific:  Specifying a file name will cause the first
# line of that file to be used as the name.  The Debian default
# is /etc/mailname.
#myorigin = /etc/mailname

smtpd_banner = $myhostname ESMTP $mail_name (Ubuntu)
biff = no

# appending .domain is the MUA's job.
append_dot_mydomain = no

# Uncomment the next line to generate "delayed mail" warnings
#delay_warning_time = 4h

readme_directory = no

# See http://www.postfix.org/COMPATIBILITY_README.html -- default to 2 on
# fresh installs.
compatibility_level = 2

# TLS parameters
#smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
#smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache

smtpd_use_tls=yes
smtp_sasl_auth_enable = yes
smtp_sasl_security_options = noanonymous
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_tls_security_level = encrypt
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt


# See /usr/share/doc/postfix/TLS_README.gz in the postfix-doc package for
# information on enabling SSL in the smtp client.

smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination
myhostname = phpmyadmin-ayesha

alias_maps = hash:/etc/aliases
alias_database = hash:/etc/aliases
mydestination = $myhostname, phpmyadmin-ayesha, localhost.localdomain, , localhost
relayhost =[smtp.gmail.com]:587
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
mailbox_size_limit = 0
recipient_delimiter = +
inet_interfaces = all
inet_protocols = ipv4

```

## 4. Process Password File

 Use **postmap** to compile and hash the contents of **sasl\_passwd**. The results will be stored in your Postfix configuration directory in the file **sasl\_passwd.db**.

```text
postmap /etc/postfix/sasl_passwd
```

## 5. Enable firewall

Update firewall to allow sending/receiving traffic on port 587

```text
$ sudo ufw allow 587/tcp
```

Your prompt will look like the one below:

```text
root@phpmyadmin-ayesha:~# sudo ufw allow 587/tcp
Rule added
Rule added (v6)
```

## 6. Restart Postfix

 Restart the Postfix service, putting your changes into effect.

```text
systemctl restart postfix.service
```

## 7. Enable "Less Secure Apps" In Gmail

By default, only the most secure sign-ins, such as logging in to Gmail on the web, are allowed for your Gmail account. To permit relay requests, log in to your Gmail account and turn on **Allow less secure apps**.

For more information, review the Google Support document "[Allowing less secure apps to access your account](https://support.google.com/accounts/answer/6010255)."

> At this point, you have made all the necessary configurations to run your mail server

## Test the Installation

You will need to test if your mail server is up and running by sending out a test email. To do so, copy the below command into the terminal and replace **&lt;recipient\_email&gt;** with your own email address.

```
$ echo "This is the body" | mail -s "Subject" <recipient_email>
```

Your setup is up and running if the email delivery was successful

## Debugging Mail Delivery

To view the logs for debugging issues with the mail server you will need to type the following command

```text
cat /var/log/mail.log
```


