# Install

To install and run the LinguistNow application, follow these steps in order listed below:


## Install front-end and backend

### Server

1. Navigate to the `server` directory.

2. Install dependencies using npm.

   ```
   npm install
   ```

3. Copy file `example.env` naming it `.env`


Note: We will start our Express server after setting up Google credentials below. 


### React app

1. Navigate to the `client` directory.

2. Install dependencies using npm.

   ```
   npm install
   ```

3. Copy file `example.env` naming it `.env`

Note: We will start our app after setting up Google credentials below. 


### Airtable Database

1. Click on Airtable share link https://airtable.com/apps6wMV6ppYNZO2L/shriM67YiDaTMkebK
  
 Note: It will say "No visible records" which is fine.  

2. Click "Use this data". This should create your own empty database with the same schema. 

3. Navigate back to `server` and in the `.env` variable `AIRTABLE_BASE_ID` with the url part that starts with "app"

4. Create a personal access token https://airtable.com/create/tokens

5. In that same `.env` variable, update `AIRTABLE_PERSONAL_ACCESS_TOKEN` with your token id (begins with `pat`)


### n8n

1. Ensure you have Node.js and npm installed on your system.

2. Install n8n globally.

   ```
   npm install n8n -g
   ```

3. Start n8n.

   ```
   n8n start
   ```

4. In the app that opened in your browser, import n8n workflow configuration in `n8n\Determine_Google_Calendar_availability.json` per https://docs.n8n.io/courses/level-one/chapter-6 (ie. Open a new workflow in your n8n instance, copy in the JSON, or select Workflow menu icon `> Import from file`)

Note: we will set the Google credentials to use for node `Check if busy` in the next step below. 

## Google OAuth setup

Follow steps in https://github.com/nicmart-dev/linguistnow/wiki/Set-up-OAuth-in-Google-Cloud


## Start our app

1. Navigate back to the root directory.

2. Install dependencies using npm.

   ```
   npm install
   ```
3. Run `npm start` which will start both React app client and Express server using the `npm-run-all` library. 

Note: After following these steps, you should have the LinguistNow application up and running, along with the n8n workflow automation tool. 

## Set up new users

By default when you run the app `http://localhost:3000/` and first sign in with Google, you'll be logged in as a linguist.
We recommend you have two Google accounts so the other can be used to sign in as a Project Manager too and you can then follow the [user journey](https://github.com/nicmart-dev/linguistnow/wiki/Sitemap-and-user-journey).

To do this:
1. Log in to the app with each Google, account, so the corresponding user row is created in Airtable. 

2. Change one of the accounts to have Project Manager role, by logging in to [Airtable](https://github.com/nicmart-dev/linguistnow/wiki/Store-user-data-in-Airtable) and then changing role for corresponding user from `Linguist` to `Project Manager`.