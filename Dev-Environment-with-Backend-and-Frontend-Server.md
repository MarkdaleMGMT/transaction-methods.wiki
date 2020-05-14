This page will help you run a local instance of the application (backend server, frontend server, and frontend app) on your local machine.

### Setting the correct node version
Before starting, we need to make sure that you're running the same node and npm version that we are currently using as well. Run the following command to check if your node version is **v10.19.0**:
```
node -v
```
If it is a different node version, consider installing [Node Version Manager (nvm)](https://github.com/nvm-sh/nvm#installing-and-updating) on your local machine to switch between different node versions.

### Setting the correct node version
Assuming that you have the correct node versions, we'll now clone the appropriate repos to run the application.
Lets first clone the FullDeployment repo and cd into it:
```
git clone https://github.com/MarkdaleMGMT/FullDeployment.git
cd FullDeployment
```
We will now clone each of the backend server, frontend server, and frontend app repos with the following command. The script will clone the develop branch for each of the repos:

```
sh cloneRepos.sh develop develop develop
```

Now we will install the dependencies needed to deploy the local instances:
```
npm install
npm install pm2@latest -g
```
### Setting up a local backend and frontend server
We will now set up a local instance of the backend and frontend server which can be accessed on [http://localhost:3000/backend](http://localhost:3000/backend) and [http://localhost:3001/frontend](http://localhost:3000/frontend) once this section is complete.

When doing the steps below, it will ask you to input credentials for database access. One of the members here will provide that to you.

First, lets wipe out the existing servers from pm2:
```
sh killServers.sh
```
Lets set up the backend ecosystem credentials with the following command:
```
sh setupBackendEcosystem.sh transaction-methods
```
Then we want to deploy the server with:
```
sh setupBackendDevServer.sh transaction-methods
```

Lets repeat the same process with the frontend-server, but this time with just one command:
```
sh setupFrontendDevServer.sh frontend-server
```

If all goes well, accessing [http://localhost:3000/backend](http://localhost:3000/backend) and [http://localhost:3001/frontend](http://localhost:3001/frontend) on a browser or through Post-man (with a GET request) should return the following:
```
{"msg":"hello! Server is up and running"}
```
### Setting Up Frontend App with local backend and frontend server

Once we have the local backend and frontend server running, we want to run the frontend app as well. Lets run the following commands to make sure that all the dependencies are installed before running the frontend app.
```
cd frontend-app
npm install
```
We'll run the frontend app locally with the following command. It should take a while but you should see a login screen on [http://localhost:3002/login](http://localhost:3002/login).
```
npm start
```
The last step is to connect our frontend-app to the local backend and frontend server from the previous section. With your favorite code editor go and edit `frontend-app/src/config/config.js`.

Currently the code should look like this:
![](https://imgur.com/m8rAqrb.jpg)


But we want it to look like this:
![](https://imgur.com/IXsB7op.jpg)

Once you have changed it, try logging into [http://localhost:3002/login](http://localhost:3002/login). If that works then your local environment is ready.

The frontend-app has hot-fixes, so whenever you change and save code on the frontend-app, your browser will change accordingly.

If everything works out well, you can try [creating an API](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Creating-and-Testing-A-New-API)