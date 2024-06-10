The client ID and secret can always be accessed from Credentials in APIs & Services
https://console.cloud.google.com/apis/credentials

Different OAuth 2.0 Client IDs created for:
* `google-auth-library` used in React app and Express server for [Google authentication](https://github.com/nicmart-dev/linguistnow/wiki/Google-Authentication)
* [n8n workflow](https://github.com/nicmart-dev/linguistnow/wiki/n8n-workflow-integration)


# Google API client ID setup instructions

## Create project and configure consent
1. Go to https://console.cloud.google.com/apis/dashboard

2. Click `CREATE PROJECT` button, choose any name

3. Click `CONFIGURE CONSENT SCREEN` button or go to your OAuth Consent Screen https://console.cloud.google.com/apis/credentials/consent

4. Select `External` and click `CREATE` button

5. Fill in mandatory fields and click `SAVE AND CONTINUE` button, and click that button again in the `Scopes` screen

6. Add your account email as test user with `ADD USERS` button, click `SAVE AND CONTINUE` button

## Create credentials
1. Go to Credentials page https://console.cloud.google.com/apis/credentials 

2. Click `Create credentials` button and select `OAuth client ID`

3. In the Application type dropdown, select `Web application`. Google automatically generates a name.

4. Under `Authorized redirect URIs`, select + ADD URI. Paste in `http://localhost:3000`.
You may also want to set `http://localhost:3000` `http://localhost:8080` `http://localhost` in `Authorized JavaScript origins` field too.

5. Select `CREATE` button and in the OAuth client created modal that appears, click `DOWNLOAD JSON`

Note: here is an article for reference for more details using n8n as reference application https://console.cloud.google.com/apis/credentials 

## Configure the app to use the client id and secret

1. Store JSON from previous step (or download from https://console.cloud.google.com/apis/credentials) in `server\config\oauth2.keys.json`

2. Navigate to `server` and `client` directories, and copy `example.env` as `.env` file in each case

3. Extract from `oauth2.keys.json` `REACT_APP_GOOGLE_CLIENT_ID` and `REACT_APP_GOOGLE_CLIENT_SECRET` and save it to `client\.env`










