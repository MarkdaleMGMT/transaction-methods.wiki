Before running any updated code, you need to ensure that your database is updated with the latest schema changes.
A target.sql file in the root folder of the project, will contain the target schema (i.e. SQL script which defines what your database structure should look like)

###  Generating a migration script

Run the node script to check for database changes and generate migration script accordingly.

```
$ npm run checkdb
```

Enter the required credentials and information you are prompted for. 
You will be prompted for **db username, db password and db name**
```
Enter database username: <db_username>
Enter database password: <db_password>
Enter database name: <db_name>
```

Sample output:
![image](https://user-images.githubusercontent.com/8964380/53855597-45341500-3f9c-11e9-8815-85ad7d885040.png)

> Note: if database is up to date, then a migration script will not be created.

Open the migration file (migrate.sql) and verify the changes 

```
$ less tmp/migrate.sql
```

### Update database with latest changes

The following command will apply all the SQL commands in migration script to the database.
Replace **<db_username>, <db_name>**. 

```
$ mysql -u <db_username> -p <db_name> < tmp/migrate.sql
```

You will be prompted for the database password. Type in the password and then hit **Enter**.

