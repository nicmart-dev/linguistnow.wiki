# Install

To install and run the LinguistNow application, follow these steps:

## Google OAuth setup

Follow steps in https://github.com/nicmart-dev/linguistnow/wiki/Set-up-OAuth-in-Google-Cloud

## Install front-end and backend

### Airtable Database

1. Click on Airtable share link https://airtable.com/apps6wMV6ppYNZO2L/shriM67YiDaTMkebK

2. CLick "Use this data"

3. In `.env` variable `AIRTABLE_BASE_ID` with the url part that starts with "app"

4. Create a personal access token https://airtable.com/create/tokens

5. Update your `.env` variable `AIRTABLE_PERSONAL_ACCESS_TOKEN` with your token id (starts with "pat")

### Server

1. Navigate to the `server` directory.

2. Install dependencies using npm.

   ```
   npm install
   ```

3. Start the Express server.
   ```
   npm start
   ```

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

4. Import n8n workflow configuration in `n8n\Determine_Google_Calendar_availability.json` per https://docs.n8n.io/courses/level-one/chapter-6 (ie. Open a new workflow in your n8n instance, copy in the JSON, or select Workflow menu icon `> Import from file`)

### React app

1. Navigate to the `client` directory.

2. Install dependencies using npm.

   ```
   npm install
   ```

3. Start the app.
   ```
   npm start
   ```

After following these steps, you should have the LinguistNow application up and running, along with the n8n workflow automation tool. You can also run it all by navigating back to the root and chain starting express server, n8n, and react app, with a single `npm start`

## Set up new users

By default when you run the app `http://localhost:3000/` and first sign in with Google, you'll be logged in as a linguist.
We recommend you have two Google accounts so the other can be used to sign in as a Project Manager too and you can then follow the [user journey](https://github.com/nicmart-dev/linguistnow/wiki/Sitemap-and-user-journey).

To change one of the accounts to have Project Manager role, log in to [Airtable](https://github.com/nicmart-dev/linguistnow/wiki/Store-user-data-in-Airtable) and change role for corresponding user from `Linguist` to `Project Manager`.