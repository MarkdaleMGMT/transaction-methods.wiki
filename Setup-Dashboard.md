This post assumes that the frontend server, backend server and database have already been setup

## Initial Setup of Dashboard
The steps in this section need to be executed only once.

#### 1. Clone the repositories with deployment scripts
```
cd ~
git clone https://github.com/Zartinad/FullDeployment.git
cd FullDeployment
```

#### 2. Install dependencies for deployment scripts
```
sh installDependancies.sh
```

You should see an output similiar to the one below:
```
 ======PACKAGE VERSIONS====== 

Node Version:
v10.16.0
NPM Version:
6.9.0
Git Version:
git version 2.20.1
PM2 Version:
3.5.1

 

You can now access your default nginx website here
<ip_address>
```

Paste the <ip_address> into the browser to ensure NGINX has been setup correctly

#### 3. Create a directory for frontend application code
```
mkdir frontend-app
```

#### 4. Clone the frontend code into the frontend-app folder. Replace **<git_repo_link>** with the link to your frontend repo.
```
cd frontend-app
git clone https://github.com/MarkdaleMGMT/frontend-app.git .
```

#### 5. Ensure that you are on the correct branch. Replace **<branch_name>** with the correct branch name.
```
git checkout <branch_name>
```

#### 6. Deploy the frontend code. The below commands will build the React App and configure NGINX.
```
cd ~/FullDeployment
sh dashboardBuild.sh frontend-app
sh nginxConfig.sh frontend-app
```

Sample output:
```
/etc/nginx/sites-available/main
ln: failed to create symbolic link '/etc/nginx/sites-enabled/main': File exists
unlink: cannot unlink '/etc/nginx/sites-enabled/default': No such file or directory
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
Dashboard available in 
<ip_address>/dashboard

```
Paste the URL at the end of the output: <ip_address>/dashboard into the browser to access the React App

## Running updated code from same repo

#### 1. Navigate to frontend-app directory
```
cd ~/FullDeployment/frontend-app
```

#### 2. Fetch the latest updates to the repo and make sure you have checked out the correct branch name (i.e. replace **<branch_name>** with the branch you want to deploy). Pull the most recent changes locally.
```
git fetch
git checkout <branch_name>
git pull origin <branch_name>
```

#### 3. Deploy the frontend code. The below commands will build the React App and configure NGINX.
```
cd ~/FullDeployment
sh dashboardBuild.sh frontend-app
sh nginxConfig.sh frontend-app
```

Sample output:
```
/etc/nginx/sites-available/main
ln: failed to create symbolic link '/etc/nginx/sites-enabled/main': File exists
unlink: cannot unlink '/etc/nginx/sites-enabled/default': No such file or directory
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
Dashboard available in 
<ip_address>/dashboard

```
Paste the URL at the end of the output: <ip_address>/dashboard into the browser to access the React App

## Running code from a new frontend repo (testing out new repos)

Delete the folder containing older repo code 
#### 1. Empty the frontend-app directory
 ```
cd ~/FullDeployment
rm -r frontend-app/*
```

#### 2. Clone the frontend code into the frontend-app folder. Replace **<git_repo_link>** with the link to your frontend repo.
```
cd frontend-app
git clone <git_repo_link> .
```

#### 3. Ensure that you are on the correct branch. Replace **<branch_name>** with the correct branch name.
```
git checkout <branch_name>
```

#### 4. Deploy the frontend code. The below commands will build the React App and also configure NGINX.
```
cd ~/FullDeployment
sh dashboardBuild.sh frontend-app
sh nginxConfig.sh frontend-app
```

Sample output:
```
/etc/nginx/sites-available/main
ln: failed to create symbolic link '/etc/nginx/sites-enabled/main': File exists
unlink: cannot unlink '/etc/nginx/sites-enabled/default': No such file or directory
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
Dashboard available in 
<ip_address>/dashboard

```
Paste the URL at the end of the output: <ip_address>/dashboard into the browser to access the React App

