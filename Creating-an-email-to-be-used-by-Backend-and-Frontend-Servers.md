Currently, the backend and frontend servers use a node library called [nodemailer](https://nodemailer.com/about/)to send emails out. Nodemailer requires an email address to send this email out. As such, this tutorial will show you how to create a valid email address using Gmail that node mailer can use.

The process is simple:

1. [Create a new google account](https://accounts.google.com/signup/v2/webcreateaccount?flowName=GlifWebSignIn&flowEntry=SignUp)

2. Once you have created an account, Google will redirect you to the account homepage. Click on the Security tab on the left.
![](https://i.imgur.com/zkIPvzl.jpg)

3. If you scroll down on the security page, you will see a section about `Less Secure Apps Access`.  Make sure that it is turned on like the image below
![](https://i.imgur.com/r0nSEje.jpg)

That's it! You can now use this email (and the password for that email) when setting up a backend and frontend server.

You can refer to [nodemailer's documentation about using Gmail](https://nodemailer.com/usage/using-gmail/) as well.