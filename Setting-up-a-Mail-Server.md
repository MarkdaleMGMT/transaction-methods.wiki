
## 1. Install Required Software

1. To begin, update your local apt package cache and then install postfix and mailutils. **Postfix** is the mail server and **Mailutils** offers a set of utilities and daemons for processing emails

```
$ sudo apt-get update
$ sudo apt-get install postfix mailutils
```

You will be prompted to configure postfix as follows:

2. Press the **down arrow** until the OK button is highlighted and then hit **Enter**

![image](https://user-images.githubusercontent.com/8964380/52656602-b106ee80-2ec4-11e9-8f59-eae03068f559.png)

3. You will then be asked to select the mail configuration type. Make sure **Internet Site** is selected and then press **Enter**

![image](https://user-images.githubusercontent.com/8964380/52656732-f3c8c680-2ec4-11e9-9242-dacbc757bd30.png)

4. Next, select a mail name. A mail name corresponds to the domain that will be used to send/receive names. **Replace the default mail name** with that of your choice and then press **Enter.** In the example below, I have set it to **phpmyadmin-ayesha** 

![image](https://user-images.githubusercontent.com/8964380/52657019-adc03280-2ec5-11e9-856f-bd2ba19375f4.png)

## 2. Configure Gmail Authentication

Create or modify a password file which will be used by Postfix to establish authentication with Gmail. Postfix configuration files reside in the directory **/etc/postfix**. 

1. Create or edit the password file:

```text
$ nano /etc/postfix/sasl_passwd
```

 2. Add the line and replace **username** and **password** your gmail credentials:

```text
[smtp.gmail.com]:587    username@gmail.com:password
```

Save and close the file \(**Ctrl+X** followed by **Y**\)

3.  Your Gmail password is stored as plain text, so make the file accessible only by root:

```text
$ chmod 600 /etc/postfix/sasl_passwd
```

## 3. Configure Postfix

There are six parameters which must be set in the Postfix configuration file **main.cf**. The parameters are:

**relayhost**, which specifies the mail relay host and port number. The host name will be enclosed in brackets to specify that no MX lookup is required.  
**smtp\_use\_tls**, which enables \(or disables\) transport layer security.  
**smtp\_sasl\_auth\_enable**, which enables \(or disables\) SASL authentication.  
**smtp\_sasl\_security\_options**, which in the following configuration will be set to empty, to ensure that no Gmail-incompatible security options are used.  
**smtp\_sasl\_password\_maps**, which specifies the password file to use. This file will be compiled and hashed by **postmap** in a later step.  
**smtp\_tls\_CAfile**, which specifies the list of certificate authorities to use when verifying server identity.

1.  Edit the main Postfix configuration file

```text
nano /etc/postfix/main.cf
```

2.  Add or modify the following values:

```text
smtpd_use_tls=yes
smtp_sasl_auth_enable = yes
smtp_sasl_security_options = noanonymous
smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
smtp_tls_security_level = encrypt
smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt
relayhost =[smtp.gmail.com]:587
inet_interfaces = all
inet_protocols = ipv4
```

3. Ensure that **smtpd\_tls\_cert\_file** and **smtpd\_tls\_key\_file** are not set. If they are in the file prepend the line with \# to comment it out like so:

```text
#smtpd_tls_cert_file
#smtpd_tls_key_file
```

Save and close the file. 

For reference, your configuration file should look similar to the one below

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


