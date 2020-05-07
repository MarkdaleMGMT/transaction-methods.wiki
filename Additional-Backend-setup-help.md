Please make sure you've completed [Editing Dev Environment with Backend and Frontend Server](https://github.com/MarkdaleMGMT/transaction-methods/wiki/Dev-Environment-with-Backend-and-Frontend-Server/).

### For Additional Local Backend Setup Help

In your code editor, go to config/config.js file, comment out "export const BACKEND_API = SERVERIP + "/backend/";"

and ensure "export const BACKEND_API = "http://localhost:3000/" + "backend/";" is not commented.

Do the same for the Frontend Sever but if that doesn't work, then uncomment "export const FRONTEND_API = SERVERIP + "/frontend/";" 

and re comment "export const FRONTEND_API = "http://localhost:3001/" + "frontend/";"
