
This post assumes that you already have the basic project setup on your Linux machine. If not, please refer to **Project Setup** wiki


Once you are logged into the server, go to the directory where your project code is downloaded by replacing **</path/to/project>** with path to where your project is downloaded

```text
cd </path/to/project>
```

List all the remote repositories

```text
git remote -v
```

In the output below you can see that origin references the github repository

```text
origin   https://github.com/MarkdaleMGMT/transaction-methods.git (fetch)
origin   https://github.com/MarkdaleMGMT/transaction-methods.git (push)
```

Make sure you are in the **&lt;branch\_name&gt;** branch 

```text
git checkout <branch_name>
```

 Fetch updates \(objects and references\) from the remote repository **origin**

```text
git fetch origin
```

 Merge the changes from the branch **&lt;branch\_name&gt;** of remote repository into your local repository

```text
git pull origin <branch_name>
```

Update project based dependencies
```text
npm install
```

Ensure database is up to data. Follow [instructions here](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Updating-Database-Schema)


Get the application ID from the below command. In this case the app\_id is 0

```text
pm2 status
```

![image](https://user-images.githubusercontent.com/8964380/50671289-f0295200-0f9e-11e9-9604-be2e6abccfa1.png)

Run the updated code.

```text
pm2 start eecosystem.config.js
```



