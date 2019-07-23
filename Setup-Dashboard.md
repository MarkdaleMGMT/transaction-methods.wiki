This post assumes that the frontend server, backend server and database have already been setup

## Initial Setup of Dashboard
The steps in this section needs to be executed only once.

1. Clone the repositories with deployment scripts
```
cd ~
git clone https://github.com/Zartinad/FullDeployment.git
cd FullDeployment
```

2. Install dependencies for deployment scripts
```
sh installDependancies.sh
```

3. Create a directory for frontend application code
```
mkdir frontend-app
```

4. Clone the frontend code into the frontend-app folder. Replace **<git_repo_link>** with the link to your frontend repo.
```
cd frontend-app
git clone https://github.com/MarkdaleMGMT/frontend-app.git .
```

5. Ensure that you are on the correct branch. Replace **<branch_name>** with the correct branch name.
```
git checkout <branch_name>
```

6. Deploy the frontend code. The below commands will build the React App and configure NGINX.
```
cd ~/FullDeployment
sh dashboardBuild.sh frontend-app
sh nginxConfig.sh frontend-app
```

## Running updated code from same repo

1. Navigate to frontend-app directory
```
cd ~/FullDeployment/frontend-app
```

2. Fetch the latest updates to the repo and make sure you have checked out the correct branch name (i.e. replace **<branch_name>** with the branch you want to deploy). Pull the most recent changes locally.
```
git fetch
git checkout <branch_name>
git pull origin <branch_name>
```

3. Deploy the frontend code. The below commands will build the React App and configure NGINX.
```
cd ~/FullDeployment
sh dashboardBuild.sh frontend-app
sh nginxConfig.sh frontend-app
```

## Running code from a new frontend repo (testing out new repos)

Delete the folder containing older repo code 
1. Empty the frontend-app directory
 ```
cd ~/FullDeployment
rm -r frontend-app/*
```

2. Clone the frontend code into the frontend-app folder. Replace **<git_repo_link>** with the link to your frontend repo.
```
cd frontend-app
git clone <git_repo_link> .
```

3. Ensure that you are on the correct branch. Replace **<branch_name>** with the correct branch name.
```
git checkout <branch_name>
```

4. Deploy the frontend code. The below commands will build the React App and also configure NGINX.
```
cd ~/FullDeployment
sh dashboardBuild.sh frontend-app
sh nginxConfig.sh frontend-app
```

