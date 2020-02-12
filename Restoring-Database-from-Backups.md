## Install required software

For Windows:
Download and install WinSCP, an ftp client which will be used to send files to and from the server:  
[https://winscp.net/eng/download.php](https://winscp.net/eng/download.php)

For Linux:
```
$ sudo apt-get install filezilla
```

For Mac:
Download and install [Filezilla](https://filezilla-project.org/download.php?platform=osx)

## Transfer backup to the server

1. Download the backup from the email to your PC. 
2. Open WinSCP and Enter the **IP address** in the **Host name** field, then fill in the **username** and **password**. Click **Login**

**Port** should be **22**

![image](https://user-images.githubusercontent.com/8964380/52917832-dd07e280-32bd-11e9-8ac0-05e096b1e0b2.png)

3. In the the left-panel, navigate to where you have downloaded the backup, on the right-panel navigate to where you want to transfer the backup. In the example below, the backup will be transferred to **/root/db\_backups**

***You will need to create the folder /root/db\_backups in order to transfer to it or choose any name and follow the same steps with that folder.***

![image](https://user-images.githubusercontent.com/8964380/52918499-bd74b800-32c5-11e9-8699-8b97c4e05e92.png)


4. Drag the file to the right to transfer the backup to the server.

![image](https://user-images.githubusercontent.com/8964380/52918492-9c13cc00-32c5-11e9-8d7f-58802bec34c9.png)

5. Login to the server using an SSH client \(e.g. PuTTY\)

6. Navigate to the directory where the backup has been transferred \(e.g. /root/db\_backups\) 

```text
$ cd /root/db_backups
```

7. Unzip the backup to extract the sql file. In the command below replace **&lt;backup\_file&gt;** with the name of your backup file \(e.g. **live-20Jan2019.sql.gz** \)

```text
$ gunzip -k <backup_file>
```

8. Check the extracted file 

```text
$ ls
```

Sample output:

```text
live-20Jan2019.sql  live-20Jan2019.sql.gz
```

9. Restore the database with the backup. In the command below replace **&lt;db\_user&gt;** with the database username, **&lt;database\_name&gt;** with database name, **&lt;sql\_backup\_file&gt;** with extracted sql file.

**Note that db_user and database_name are the same as set up in [Backend Setup](https://github.com/MarkdaleMGMT/fulldeployment/wiki/Backend-setup) credentials

```text
$ mysql -u <db_user> -p <database_name> < <sql_backup_file>
```

Sample command:

```text
$ mysql -u app -p live < 'live-20Jan2019.sql
```

It will then prompt you for a password as show in the screenshot below. Enter the password and hit **Enter**

![image](https://user-images.githubusercontent.com/8964380/52918396-85b94080-32c4-11e9-97b7-e8033c60467f.png)

If no messages are returned back, it means that the database is restored.


