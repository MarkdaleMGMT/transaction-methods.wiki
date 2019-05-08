## Setup Core Back-End

1. Create a directory for your core back-end server.

```
cd ~
mkdir core-server
```

2. Navigate to the **core-server** directory and download the source code. The `master` branch contains the stable code for core server.

```
cd core-server
git clone https://github.com/MarkdaleMGMT/transaction-methods.git .
git checkout <the_branch>
```
>Note: Replace <the_branch> with "master" or the branch you're deploying.

3. Import schema into database from target.sql file. Replace **<username>**, **<db_name>** in the command below. Enter the phpMyAdmin password when prompted.

```
mysql -u admin -p <db_name> < target.sql
```
>Note: phpMyAdmin password is long. Copy the password and right click beside the prompt `Enter password:` and hit enter. The password will not show. Appropriate warnings will be shown for empty/invalid passwords.

#### Configure and run core server

Ensure that the server is configured to run on port 3000, this can be verified by looking at the port variable in server.js file.

1. Open server.js for editing
```
nano server.js
```

2. Ensure that the port is set to 3000 as shown below. Close the file.
```
//server.js
const port = 3000 // port
```

3. Install project-related dependencies

```
npm install
```
4. Ensure database is up to data. See [Updating Database Schema](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Updating-Database-Schema)

5. Rename the sample-ecosystem.config.js to ecosystem.config.js. 

```text
mv sample-ecosystem.config.js ecosystem.config.js
```
6. Edit **ecosystem.config.js**.

```text
nano ecosystem.config.js
```

Output:
```
module.exports = {
 ...
  ...
    env: {
      NODE_ENV: 'development',
      DB_USER:<db_username>,
      DB_HOST:<server_ip>,
      DB_PASS:<db_password>,
      DB_DATABASE:<db_name>,
      INVESTMENT_ACNT:<investment_acnt_username>,
      RAKE_ACNT:<rake_acnt_username>
    },
    env_production: {
      NODE_ENV: 'production',
      DB_USER:<db_username>,
      DB_HOST:<server_ip>,
      DB_PASS:<db_password>,
      DB_DATABASE:<db_name>,
      INVESTMENT_ACNT:<investment_acnt_username>,
      RAKE_ACNT:<rake_acnt_username>
    }
  }],
  ...
...
};
```
7. Replace the following within **env:{}** and **env_production:{}**:
* <db_username> 
* <server_ip>
* <db_password>

Found in previously saved phpMyAdmin Credentials:
```
 * phpMyAdmin: http://<server_ip_address>/phpmyadmin
    Username: <user_name>
    Password: <php_my_admin_password>
```

* <db_name> - i.e *live*
* <investment_acnt_username> - *any*
* <rake_acnt_username> - *any*

8. Write down **investment account's username and rake account's username**. Save and exit the file by pressing ctrl + x. Enter "Y" to confirm and hit enter.

9. Start the node server using pm2

```
pm2 start ecosystem.config.js
```

10. View the logs for the core back-end server

```text
pm2 log server
```

Sample output. The server is running on port 3000

![image](https://user-images.githubusercontent.com/8964380/52172063-dc0b7880-2735-11e9-96f5-8bbcdf0d1fca.png)
