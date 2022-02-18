# The Future

#### Semantic Versioning

-  Decide on version numbers and keep them consistant between `package.json` files.

#### Production Deployment

-  Use the `dev` branch for testing Heroku functionality and keep the `main` branch with a working build.
-  Decide on a name for `main` branch deployment in Heroku

#### User Sessions

-  Implement user sessions, local storage and or cookies to monitor users.

#### User Accounts

-  Implement user accounts and authentication
-  Implement database and data requests from app to server
-  requires a proxy address in the `app/package.json`
   ```json
   "proxy": "http://localhost:4500"
   ```
