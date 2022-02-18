# Bugs & Mishaps

### 7 Feb 2022

#### React app would not build. 

- Solved with [recommended solution](https://stackoverflow.com/questions/70715794/typeerror-minicssextractplugin-is-not-a-constructor/70716720) from Stack Overflow.

```bash
# Fix = add exact version of dependency in `package.json`.

$ npm install --save-exact mini-css-extract-plugin@2.4.5
```

```json
"dependencies": {
    "mini-css-extract-plugin": "2.4.5",
  },
```

#### Heroku requires node version in `package.json`

```json
"engines":{
  "node": "16.13.0"
}
```

### 18 Feb 2022

### Heroku build failed after merge

-  Merged `server_api` branch into `dev` branch. Heroku build failed.
  ```bash
  # Log error

  The 'npm ci' command can only install with an existing package-lock.json ...
  ```
-  Real error seemed to be a mismatched `package.json` and `package-lock.json`. A dev dependency was missing.
-  Adding dev dependency to `package.json` solved problem. Heroku build successful.
-  Future fix may be to delete and rebuild `package-lock.json`

### The future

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

