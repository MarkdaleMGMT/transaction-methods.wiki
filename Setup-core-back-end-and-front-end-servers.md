## Setup Core Back-End

1. Create a directory for your core back-end server.

```
cd ~
mkdir core-server
```

2. Navigate to the **core-server** directory and download the source code. 

```
cd core-server
git clone https://github.com/MarkdaleMGMT/transaction-methods.git .
git checkout feature-multiple-currency
```
>Note: Replace **feature-multiple-currency** with the branch your deploying.

3. Import schema into database from target.sql file. Enter the command below then enter the phpMyAdmin password when prompted.

```
mysql -u admin -p live < target.sql
```
>Note: Copy the password and right click beside the prompt `Enter password:` to paste into terminal and hit enter. 


Successful output:
```
Enter password:
root@your-server:~/core-server#
```


### Configure and run core server

Ensure that our still in the **core-server** directory.

1. Open server.js for editing
```
nano server.js
```

2. Ensure that the port variable is set to 3000 as shown below. 
```
//server.js
const port = 3000 // port
```

Press ctrl + x to exit the file.

3. Install project-related dependencies

```
npm install
```
4. Copy the sample-ecosystem.config.js file to ecosystem.config.js. 

```text
cp sample-ecosystem.config.js ecosystem.config.js
```
5. Enter the command below to reconfigure the ecosystem.config.js. 

```
./ecosystem_config_script.sh
```

Follow the prompts by entering your **server ip address** and **password for mysql user 'app'** one at a time and press enter.

6. Inspect the file by entering the command below. 

```
nano ecosystem.config.js
```

Make sure it looks like the Output where **<server_ip>** and **<db_password>** are replaced with your information. Close the file after inspection with ctrl + x.

Output:
```
module.exports = {
  apps : [{
    name: 'server',
    script: "npm",
    args : "start server.js",
    // script: './server.js',

    // Options reference: https://pm2.io/doc/en/runtime/reference/ecosystem-file/
    // args: 'one two',
    instances: 1,
    autorestart: true,
    watch: false,
    max_memory_restart: '1G',
    env: {
      NODE_ENV: 'development',
      DB_USER:'app',
      DB_HOST:<server_ip>,
      DB_PASS:<db_password>,
      DB_DATABASE:'live',
      INVESTMENT_ACNT:'investment_user',
      RAKE_ACNT:'rake_user'
    },
    env_production: {
        NODE_ENV: 'development',
      DB_USER:'app',
      DB_HOST:<server_ip>,
      DB_PASS:<db_password>,
      DB_DATABASE:'live',
      INVESTMENT_ACNT:'investment_user',
      RAKE_ACNT:'rake_user'
    }
  }]
};
```
7. Start the node server using pm2

```
pm2 start ecosystem.config.js
```

8. View the logs for the core back-end serve. 

```text
pm2 log server
```

Sample output. The server is running on port 3000

![image](https://user-images.githubusercontent.com/8964380/52172063-dc0b7880-2735-11e9-96f5-8bbcdf0d1fca.png)

Press ctrl + c to exit.

## Setup Frontend Server

1. Create a directory for your core back-end server.

```
cd ~
mkdir frontend-server
```

2. Navigate to the **frontend-server** directory and download the source code. 

```
cd frontend-server
git clone https://github.com/MarkdaleMGMT/frontend-server.git .
git checkout develop
```
>Note: Replace **develop** with the branch your deploying.

3. Configure the database connection with your own server credentials. Change **<db_host_ip>**, **<db_user>** and **<db_password>**
```
nano config/components/mysql.js
```

Sample mysql.js:
```
module.exports = mysql_config = {
    host: <db_host_ip>,
    user: <db_user>,
    password: <db_password>,
    database: live,
    multipleStatements: true,
    connectionLimit : 10
}

```
Save and close the file.

4. Start the frontend server
```
npm install
pm2 start frontend-server.js
```
5. Verify the status of the frontend server

```text
pm2 log frontend-server
```

Sample output. The server is running on port 3001

![image](https://user-images.githubusercontent.com/8964380/61338795-2591e080-a809-11e9-8013-545e0d6f6a07.png)


Press ctrl + c to exit.




Step 5: [NGINX Setup](https://github.com/MarkdaleMGMT/transaction-methods/wiki/NGINX-Setup)