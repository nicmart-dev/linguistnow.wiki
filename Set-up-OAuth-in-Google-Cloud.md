The client ID and secret can always be accessed from Credentials in APIs & Services
https://console.cloud.google.com/apis/credentials

OAuth 2.0 Client ID and secret created for `google-auth-library` used in React app and Express server for [Google authentication](https://github.com/nicmart-dev/linguistnow/wiki/Google-Authentication)


# Google API client ID setup instructions

## Create project
1. Go to https://console.cloud.google.com/apis/dashboard

2. Click `CREATE PROJECT` button, choose any name

## Configure consent screen

1. Click `CONFIGURE CONSENT SCREEN` button or go to your OAuth Consent Screen https://console.cloud.google.com/apis/credentials/consent

2. Select `External` and click `CREATE` button

3. Fill in mandatory fields and click `SAVE AND CONTINUE` button, and click that button again in the `Scopes` screen

4. Add your account email as test user with `ADD USERS` button, click `SAVE AND CONTINUE` button

Note: please set up at least 2 Google accounts to use as test users, one of which we will later [set up in Airtable](https://github.com/nicmart-dev/linguistnow/wiki/Install-instructions#set-up-new-users) with  `Project Manager` role (the other being created automatically upon first login in the app with `Linguist` role. 

## Create credentials

1. Go to Credentials page https://console.cloud.google.com/apis/credentials 

2. Click `Create credentials` button and select `OAuth client ID`

3. Now we will create two sets, one to be used by the Google Auth library in our app, and another by the [n8n](https://github.com/nicmart-dev/linguistnow/wiki/n8n-workflow-integration#action-nodes) workflow `Check when busy` action node

### Google Auth library credential

1. In the Application type dropdown, select `Web application` and give it a recognizable name like `google-auth-library`

2. Under `Authorized redirect URIs`, select + ADD URI. Paste in `http://localhost:3000`.
You may also want to set `http://localhost:3000` `http://localhost:8080` `http://localhost` in `Authorized JavaScript origins` field too.

3. Select `CREATE` button

4. In the OAuth client created modal that appears, click `DOWNLOAD JSON`

### n8n credential

1. In the Application type dropdown, select `Web application` and name it `n8n`

2. Under `Authorized redirect URIs`, select + ADD URI. Paste in `http://localhost:5678/rest/oauth2-credential/callback`.
3. Set `http://localhost:5678` in `Authorized JavaScript origins` field too.

4. Select `CREATE` button


Note: here is an article for reference for more details using n8n as reference application https://console.cloud.google.com/apis/credentials 

## Configure to use the client id and secret

### in our app

Prerequisite: complete [install](https://github.com/nicmart-dev/linguistnow/wiki/Install-instructions#install-front-end-and-backend) of React app and server. 

1. Download JSON from `google-auth-library` credential (which you downloaded from an earlier step, or from https://console.cloud.google.com/apis/credentials) to `server\config\oauth2.keys.json`

2. Navigate to `server` and `client` directories, and copy `example.env` as `.env` file in each case

3. Extract from `oauth2.keys.json` `REACT_APP_GOOGLE_CLIENT_ID` and `REACT_APP_GOOGLE_CLIENT_SECRET` and save it to `client\.env`

### in n8n workflow

Prerequisite: complete [install and import](https://github.com/nicmart-dev/linguistnow/wiki/Install-instructions#n8n) of n8n configuration. 

1. Open action node `Check when busy`

2. Enter your new Client ID and Client Secret from Google Cloud Console in the credentials modal.

3. Select Sign in with Google to complete your Google authentication.

4. Save your new credentials. 

Note: here is an article for reference for more details about this node https://docs.n8n.io/integrations/builtin/credentials/google/oauth-generic/








