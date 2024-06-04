
**1. Introduction:**
   - The purpose of this document is to outline the integration of n8n, an open-source workflow automation tool, into the LinguistNow application. 

**2. Overview:**
   - N8N will be used to automate the process of checking linguists' availability by integrating with their Google Calendars.
   - This integration will allow LinguistNow to streamline the scheduling process and ensure efficient allocation of translation tasks.

**3. Integration Steps:**
   - **Step 1: Setting up N8N:**
     - Install and configure n8n on a server or cloud platform.
     - Set up the necessary credentials for accessing Google Calendar APIs.

   - **Step 2: Creating N8N Workflow:**
     - Create a new workflow in n8n.
     - Add a Webhook trigger node to listen for incoming requests from the LinguistNow application.
     - Configure the Webhook node to accept POST requests and parse the payload containing calendar IDs.

   - **Step 3: Fetching Calendar Events:**
     - Use Google Calendar nodes to fetch events from the selected calendars.
     - Filter the events based on the linguist's availability criteria, such as date and time.

   - **Step 4: Sending Notification:**
     - If available, send a notification or response back to the LinguistNow application indicating the linguist's availability.
     - Include relevant details such as the linguist's name, available time slots, and any additional instructions.

**4. Payload Structure:**
   - The payload sent from LinguistNow to n8n should include the following information:
     - Array of calendar IDs representing the selected calendars for a linguist.
     - Access token of given user