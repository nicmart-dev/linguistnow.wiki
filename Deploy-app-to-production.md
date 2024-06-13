We will be deploying both client and server together, with the Express server at the root, and React app in the `client` folder.

# Prepare app for deployment
The below was extracted from [these instructions](https://medium.com/geekculture/build-and-deploy-a-web-application-with-react-and-node-js-express-bce2c3cfec32#:~:text=npm%20run%20dev-,Deployment,-Before%20deploying%20the).

##  Loading credentials from environment variables
In `server` folder, move `oauth2.keys.json` to `.env` per https://cloud.google.com/nodejs/docs/reference/google-auth-library/latest#loading-credentials-from-environment-variables

## Optional: If server and client on same host provider
Prerequisite: move Express server from `server` folder to the root of the repository.

1. Update `Package.json` at the root
```js 
"scripts": {
  "start": "node app",
  "client": "npm start --prefix client",
  "build": "npm run build --prefix client"
}
```

2. Run `npm run build`

3. Add the following route in `server.js`
```js
 // Catch all requests that don't match any route
    this.app.get("*", (req, res) => {
      res.sendFile(
        path.join(__dirname, "../client/build/index.html")
      );
    });
```

# Deploy app

