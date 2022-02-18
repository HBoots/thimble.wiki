# The Future

-  Decide on version numbers and keep them consistant between `package.json` files.
-  Use the `dev` branch for testing Heroku functionality and keep the `main` branch with a working build.
   -  name for `main` branch deployment
-  Implement user sessions, local storage and or cookies to monitor users.
-  Implement user accounts and authentication
-  Implement database and data requests from app to server
   -  requires a proxy address in the `app/package.json`
   ```json
   "proxy": "http://localhost:4500"
   ```
