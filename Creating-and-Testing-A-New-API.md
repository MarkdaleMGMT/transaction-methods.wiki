This page assumes that you have successfully set up a local backend and frontend server alongside your frontend app. If not, go do the steps found at [Dev Environment Setup](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Dev-Environment-with-Backend-and-Frontend-Server)

This page also assumes that you know about Restful API because by the end of this you'll be testing if your API works. Now let's open up your favorite code editor as we'll be creating a new API under the transactions-method folder.

### Project Structure
* When we go to [transactions-method/app/index.js](https://imgur.com/T0AbKcf), notice that there is an `app.use( ... )` function for each of the folders found in the `transactions-method/app/`. 
* If we go into `transactions-method/app/payments/index.js`, we find a similar index.js file but this time there is either an `app.post( ... )` or `app.get( ... )` call for each file in `transactions-method/app/payments/index.js`. 
* Going in one more layer into `transactions-method/app/payments/secret.js`, `transactions-method/app/payments/receiver.js`, or `transactions-method/app/payments/check_deposit.js`, we see that they all share similar pattern below:

```
const crypto = require('crypto'); //Import relevant functions

module.exports = async function secret(req, res){ //Export a function with the same filename
    try{
      let user = req.body.username; // Extract relevant data from req.body

      // Process the relevant information
      const hash = crypto.createHmac('sha256', user)
                   .update("qoinify")
                   .digest('hex');
      
      // Return something back with res.send
      res.send({"hash": hash.slice(0,6)})
    }
    catch(err){
      console.error(err);
      res.status(400).send({msg: 'Error in processing withdrawal', error:err.message});
    }
  };
```
Using this project structure, we can copy the patterns and create an api with the same format

### Creating an API

Our task is to create an API such that when a user makes a POST request to `/backend/contact/hello` with their username as a part of the request body, the backend server will respond "Hello [username]" as a msg.

1. Since we want to create `/backend/contact/hello` a valid API path, lets first create a `hello.js` file in `transaction-methods/app/contact`
2. Copy over the following code template into `hello.js`:
```
module.exports = async function hello(req, res){ //Export a function with the same filename
    try{
      
    }
    catch(err){
      console.error(err);
      res.status(400).send({msg: 'Error in processing withdrawal', error:err.message});
    }
  };
```
3. Since we expect the user to send their username as part of the request body, lets create a local variable to extract that:
```
module.exports = async function hello(req, res){ //Export a function with the same filename
    try{
      let username = req.body.username
    }
    catch(err){
      console.error(err);
      res.status(400).send({msg: 'Error in processing withdrawal', error:err.message});
    }
  };
```
4. We want to create message such that it is in the form "Hello [username]":
```
module.exports = async function hello(req, res){ //Export a function with the same filename
    try{
      let username = req.body.username
      let user_msg = "Hello" + req.body.username

    }
    catch(err){
      console.error(err);
      res.status(400).send({msg: 'Error in processing withdrawal', error:err.message});
    }
  };
```
5. Now return that message to that user using `res`:
```
module.exports = async function hello(req, res){ //Export a function with the same filename
    try{
      let username = req.body.username
      let user_msg = "Hello" + username
      res.send({"msg": user_msg})
    }
    catch(err){
      console.error(err);
      res.status(400).send({msg: 'Error in processing withdrawal', error:err.message});
    }
  };
```
6. We are done with the new file, we just need to add the path to index.js found in `transaction-methods/app/contact`. Add the following line at the end of the file `transaction-methods/app/contact/index.js`. This line basically says that we want to add POST request path under `/hello`, that uses the `./hello` file found under this folder i.e (`transaction-methods/app/contact`)
```
app.post('/hello', require('./hello'));
```
7. Once that is done, let's restart the backend server with either of the following commands:

From the transactions-method folder run:
``` 
pm2 restart ecosystem.config.js
```

Or, from the Full-Deployment server fun:
``` 
sh restartServer.sh transaction-method
```
### Testing w/ Postman
To test if your new API works properly, we can use [Postman](https://www.postman.com/) to test the request
1. Open Postman
2. Create and save a new request from Postman with your new API path (http://localhost:3001/backend/contact/hello)
3. Your request should look like the following
![Header Tab](https://imgur.com/MpSTPkz.jpg)
![Body Tab](https://imgur.com/D6uWNWP.jpg)
4. Click send and it should return
```
msg: "hello newuser123"
```
### Concluding Remarks:

Everytime we make change to the codebase for the backend or frontend server, we need to restart pm2. So if you are in a situation where nothing changes, make sure that you ran `sh restartServer.sh transaction-method` or `sh restartServer.sh frontend-server`. If you are debugging, you can look into `pm2 log` to see the outputs of console.log commands.
