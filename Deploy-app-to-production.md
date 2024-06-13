We will be deploying both client and server together, with the Express server at the root, and React app in the `client` folder.

# Prepare app for deployment
The below was extracted from [these instructions](https://medium.com/geekculture/build-and-deploy-a-web-application-with-react-and-node-js-express-bce2c3cfec32#:~:text=npm%20run%20dev-,Deployment,-Before%20deploying%20the).

##  Loading credentials from environment variables
In `server` folder, move `oauth2.keys.json` to `.env` per https://cloud.google.com/nodejs/docs/reference/google-auth-library/latest#loading-credentials-from-environment-variables, or just [externalize](https://chatgpt.com/share/57a5e6e4-bc5c-4ee8-a356-495085c84095) 3 variables from `authController.js`

```js 
// Download your OAuth2 configuration from Google Developers Console
const keys = require('../config/oauth2.keys.json');

// Create an oAuth client to authorize the API call.  Secrets are kept in a `keys.json` file,
// which should be downloaded from the Google Developers Console.
const oAuth2Client = new OAuth2Client(
    keys.web.client_id,
    keys.web.client_secret,
    keys.web.redirect_uris[0]
);
```
If using Render as hosting provider, an alternative solution is to store `oauth2.keys.json` as a [secret file](https://docs.render.com/configure-environment-variables#secret-files.), and [configure the code](https://chatgpt.com/share/57a5e6e4-bc5c-4ee8-a356-495085c84095) to access it so it works both locally and when deployed.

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

