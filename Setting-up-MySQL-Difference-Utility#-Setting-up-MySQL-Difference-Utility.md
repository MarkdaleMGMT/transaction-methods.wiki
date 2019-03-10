## 1. Install Dependencies

Check the php version installed on your server

```text
php --version
```

It can be seen from the sample output below that php 7.2 is running on the instance \(**version**=**7.2**\)

```text
root@phpmyadmin-ayesha:~/transaction-methods# php --version
PHP 7.2.15-0ubuntu0.18.04.1 (cli) (built: Feb  8 2019 14:54:22) ( NTS )
Copyright (c) 1997-2018 The PHP Group
Zend Engine v3.2.0, Copyright (c) 1998-2018 Zend Technologies
    with Zend OPcache v7.2.15-0ubuntu0.18.04.1, Copyright (c) 1999-2018, by Zend                                                                                                              Technologies
root@phpmyadmin-ayesha:~/Markdale_Financial/transaction-methods# php --version
PHP 7.2.15-0ubuntu0.18.04.1 (cli) (built: Feb  8 2019 14:54:22) ( NTS )
Copyright (c) 1997-2018 The PHP Group
Zend Engine v3.2.0, Copyright (c) 1998-2018 Zend Technologies
    with Zend OPcache v7.2.15-0ubuntu0.18.04.1, Copyright (c) 1999-2018, by Zend Technologies

```

Update the package manager cache by running

```text
sudo apt-get update
```

Install required dependencies, replace php7.2-cli with the php**version**-cli depending on the version extracted from the prior step 

```
sudo apt-get install curl php7.2-cli git
```

## 2. Download and Install Composer

Install composer

```bash
curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```

 This will download and install Composer as a system-wide command named `composer`, under `/usr/local/bin`. The output should look like this:

```text
Output
#!/usr/bin/env php
All settings correct for using Composer
Downloading...

Composer successfully installed to: /usr/local/bin/composer
Use it: php /usr/local/bin/composer
```

To test your installation, run:

```text
composer
```

And you should get output similar to this:

```text
Output
   ______
  / ____/___  ____ ___  ____  ____  ________  _____
 / /   / __ \/ __ `__ \/ __ \/ __ \/ ___/ _ \/ ___/
/ /___/ /_/ / / / / / / /_/ / /_/ (__  )  __/ /
\____/\____/_/ /_/ /_/ .___/\____/____/\___/_/
                    /_/
Composer version 1.0-dev (9859859f1082d94e546aa75746867df127aa0d9e) 2015-08-17 14:57:00

Usage:
 command [options] [arguments]

Options:
 --help (-h)           Display this help message
 --quiet (-q)          Do not output any message
 --verbose (-v|vv|vvv) Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug
 --version (-V)        Display this application version
 --ansi                Force ANSI output
 --no-ansi             Disable ANSI output
 --no-interaction (-n) Do not ask any interactive question
 --profile             Display timing and memory usage information
 --working-dir (-d)    If specified, use the given directory as working directory.

```

This means Composer was successfully installed on your system.

## 3. Add composer to the PATH variable

Edit **.bash\_profile** to update the PATH variable with composers binary files

```text
nano ~/.bash_profile
```

Go to the end of the file \(by pressing the down arrow\) and paste the following line. Save and close file once done.

```text
export PATH="$PATH:$HOME/.composer/vendor/bin"
```

Load any functions file into the current command prompt

```text
source ~/.bash_profile
```

## 4. Install MySQL Difference Utility 

Install **php-mysql-diff** utility. This will generate migration scripts when the database schema gets

```text
composer global require camcima/php-mysql-diff
```



