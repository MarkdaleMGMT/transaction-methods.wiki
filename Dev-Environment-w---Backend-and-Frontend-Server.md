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
Now we will install the dependencies needed to deploy a local instance:
```
npm install
```
