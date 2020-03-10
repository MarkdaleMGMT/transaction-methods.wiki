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
Using this project structure, we can copy the patterns and create an api with the following format

### Creating an API to return a simple string