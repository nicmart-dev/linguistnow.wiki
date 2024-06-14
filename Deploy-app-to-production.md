The Node Express `server` folder has been deployed to Render on https://linguistnow.onrender.com/. The React app will be deployed to Netlify.

# Prepare app for deployment

##  Loading credentials from secret file

1. Store the [secret file](https://docs.render.com/configure-environment-variables#secret-files.) on Render
    * Go to your service in Render.
    * Click on the Environment tab.
    * In the Secret Files section, add your oauth2.keys.json file.

  <img width="319" alt="image" src="https://github.com/nicmart-dev/linguistnow/assets/10499747/d98db459-e290-4e4b-81f1-36b8f0ecdbe8">


2. Access the Secret File in Your Code

Render mounts secret files into a special directory at runtime `/etc/secrets`. To access this directory when deployed but the different ones when running locally, here's how the `authController.js` code was [adjusted](https://github.com/nicmart-dev/linguistnow/commit/35a082a46719779abecc5998f6fdd8749fe0ff98) to read the oauth2.keys.json file from those different paths.

```js 
const fs = require('fs');
const path = require('path');

// Define the possible paths
const localPath = path.join(__dirname, '../config/oauth2.keys.json');
const hostingProviderPath = path.join('/etc/secrets', 'oauth2.keys.json');

// Determine which path to use for OAuth2 configuration from Google Developers Console
const secretFilePath = fs.existsSync(localPath) ? localPath : hostingProviderPath;

console.log(`Using secret file path: ${secretFilePath}`);

const keys = require(secretFilePath);

// Create an oAuth client to authorize the API call.  Secrets are kept in a `keys.json` file,
// which should be downloaded from the Google Developers Console.
const oAuth2Client = new OAuth2Client(
    keys.web.client_id,
    keys.web.client_secret,
    keys.web.redirect_uris[0]
);
```


# Deploy app

## Create web service on Render

A new [Web Service](https://dashboard.render.com/create?type=web) was created on Render, choosing to _Build and deploy from a Git repository_, and `server` folder on our repo chosen as the [root folder](https://docs.render.com/monorepo-support#root-directory) to deploy from.

<img width="429" alt="image" src="https://github.com/nicmart-dev/linguistnow/assets/10499747/ae8f5a75-251d-4b13-87a9-e7528f8f05c8">

## Set environment variables

The `.env` variable was copied over to the _Environment_ section on the Render server, per [this help guide](https://docs.render.com/configure-environment-variables).
Airtable variables were set per [install instructions](https://github.com/nicmart-dev/linguistnow/wiki/Install-instructions#airtable-database), and the rest from the [example.env](https://github.com/nicmart-dev/linguistnow/blob/main/server/example.env) file.

<img width="291" alt="image" src="https://github.com/nicmart-dev/linguistnow/assets/10499747/a5e6a62e-6452-4bcb-a24c-18f0563fecd9">


