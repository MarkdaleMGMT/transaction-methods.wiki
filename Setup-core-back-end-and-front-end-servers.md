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
git checkout master
```
>Note: Replace **master** with the branch you're deploying ie. **feature-multiple-currency**.

3. Import schema into database from target.sql file. Enter the command below then enter the phpMyAdmin password when prompted.

```
mysql -u admin -p live < target.sql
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
4. Copy the sample-ecosystem.config.js to ecosystem.config.js. 

```text
cp sample-ecosystem.config.js ecosystem.config.js
```
5. Enter the command below to reconfigure the ecosystem.config.js and follow the prompts. You will use the **user** and **password** you set up from 3. My SQL Configuration.

```
./ecosystem_config_script.sh
```

Output:
```
Enter server IP: xxx.xxx.xxx.xx
Enter mysql database user: app
Enter password: superlongpassword
```

6. Inspect the file by entering the command below. Make sure it looks like the Output where **<db_username>**, **<server_ip>**, and **<db_password>** are replaced with your information. Close the file after inspection.

```
nano ecosystem.config.js
```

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
      DB_USER:<db_username>,
      DB_HOST:<server_ip>,
      DB_PASS:<db_password>,
      DB_DATABASE:'live',
      INVESTMENT_ACNT:'investment_user',
      RAKE_ACNT:'rake_user'
    },
    env_production: {
        NODE_ENV: 'development',
      DB_USER:<db_username>,
      DB_HOST:<server_ip>,
      DB_PASS:<db_password>,
      DB_DATABASE:'live',
      INVESTMENT_ACNT:'investment_user',
      RAKE_ACNT:'rake_user'
    }
  }],

  deploy : {
    production : {
      user : 'node',
      host : '212.83.163.1',
      ref  : 'origin/master',
      repo : 'git@github.com:repo.git',
      path : '/var/www/production',
      'post-deploy' : 'npm install && pm2 reload ecosystem.config.js --env production'
    }
  }
};
```
7. Start the node server using pm2

```
pm2 start ecosystem.config.js
```

8. View the logs for the core back-end server

```text
pm2 log server
```

Sample output. The server is running on port 3000

![image](https://user-images.githubusercontent.com/8964380/52172063-dc0b7880-2735-11e9-96f5-8bbcdf0d1fca.png)
