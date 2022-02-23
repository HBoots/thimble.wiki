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

#### Heroku build failed

- Heroku could not find Node version.
- Simple fix.  Add the following to `package.json`...

```json
"engines":{
  "node": "16.13.0"
}
```

### 18 Feb 2022

#### Heroku build failed after merge

-  Merged `server_api` branch into `dev` branch. Heroku build failed.
  ```
  # Heroku build log error

  The 'npm ci' command can only install with an existing package-lock.json ...
  ```
-  Real error seemed to be a mismatched `package.json` and `package-lock.json`. A dev dependency was missing.
-  Adding dev dependency to `package.json` solved problem. Heroku build successful.
-  Future fix may be to delete and rebuild `package-lock.json`

EDIT: Apparently deleting `package-lock.json` is bad.  For a small brand new application like this the overall effect would probably be fine since the app will probably run with the latest version of everything (except as noted above).  But a larger more complex application could easily crash if the map of dependencies and their versions is suddenly gone. The fix for this problem is probably to spend more time reviewing the conflicts.  