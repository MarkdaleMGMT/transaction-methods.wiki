Please make sure you've completed [Editing Dev Environment with Backend and Frontend Server](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Dev-Environment-with-Backend-and-Frontend-Server/).

### For Additional Local Backend Setup Help

In your code editor, go to config/config.js file, comment out "export const BACKEND_API = SERVERIP + "/backend/";"

and ensure "export const BACKEND_API = "http://localhost:3000/" + "backend/";" is not commented.

Do the same for the Frontend Sever but if that doesn't work, then uncomment "export const FRONTEND_API = SERVERIP + "/frontend/";" 

and re comment "export const FRONTEND_API = "http://localhost:3001/" + "frontend/";"

#### Open Terminal
Go to your terminal and run 
```
sh setupBackendDevServer.sh transaction-methods
```
```
sh setupFrontendDevServer.sh frontend-server
```
```
sh restartServer.sh transaction-methods
```
#### Viewing Backend changes
After making changes to backend code restart the backend by running:
```
sh setupBackendDevServer.sh transaction-methods
```
and
```
sh restartServer.sh transaction-methods
```
Install pm2 by running:
```
npm install -g pm2 
```
Then run:
```
pm2 log
```
to view console log statements in your code.

You can also view more lines by running:
```
pm2 log --lines 100(or whatever number you desire)
```

### Remove Node Modules if needed
Sometimes you may notice an error with node modules in the console log after running pm2 log. 
In order to fix this, run:
```
rm node_modules/
```
then:
```
rm -r -f node_modules/
```
followed by:
```
rm -r -f node_modules
```
and then:
```
sudo rm -r -f node_modules
```
next:
```
ls
```
followed by:
```
rm package-lock.json 
```
then:
```
npm install
```
Then restart the Frontend Server.