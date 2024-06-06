# 1. Introduction
The purpose of this document is to outline the integration of n8n, an open-source workflow automation tool, into the LinguistNow application.

# 2. Overview
N8N will be used to automate the process of checking linguists' availability by integrating with their Google Calendars. This integration will allow LinguistNow to streamline the scheduling process and ensure efficient allocation of translation tasks.

# 3. n8n Workflow Configuration

Latest version was downloaded from n8n UI to repo under `n8n\Determine_Google_Calendar_availability.json`
<img width="957" alt="image" src="https://github.com/nicmart-dev/linguistnow/assets/10499747/78bd0c60-05d2-41e6-9fa9-969e124f2850">


## Webhook Trigger
Configure a Webhook node to trigger the workflow. This node will receive the list of calendar IDs and access token as inputs.

## Availability Calculation
Use Function nodes or existing nodes to calculate user availability based on the fetched events. Determine available time slots by analyzing event timings and durations. Consider the availability of each user across the combined calendars.

### Stringify calendar list

This node takes the input items and adds a new field called 'parsedCalendarIds' to the JSON of each one. It parses the list of calendar IDs received from the previous node and converts them into an array of objects with an 'id' property. The resulting array is then stringified and added to the 'parsedCalendarIds' property of the input JSON.


### Return free time slots

This node calculates the free time slots based on the combined availability received from the previous node. It finds the gaps between busy times and returns them as free slots.

### Check when busy

This node sends an HTTP POST request to the Google Calendar API to check when the specified calendars are busy within the defined time window. It uses the time window and calendar IDs obtained from previous nodes to construct the request body.

### List when busy across all calendars

This node aggregates the busy slots across all calendars received from the previous node. It combines the busy slots into a single array and sorts them by start time.


### Exclude weekend

This node filters out weekend slots from the list of free slots received from the previous node. It ensures that only weekdays are considered for scheduling.


### Exclude non-working hours

This node removes non-working hours from the free slots received from the previous node. It adjusts the slots to exclude times outside the defined working hours.


### Ensure at least 8h free each day

This node checks if each day has at least 8 hours of free time. It calculates the working hours for each day based on the input slots and compares them against the minimum required hours.


### Define variables
Those variables are used by _HTTP request_, and _Code_ nodes. In the future, several or all of them could be passed on to webhook from the app Express server for better UX.

#### Set Time Window

This node defines the time window to look for free slots. It sets the 'timeMin' and 'timeMax' parameters based on the current date and time window specified in the configuration.

#### Set min hours per day

This node sets the minimum hours required per day. It defines the minimum number of hours that should be available each day for scheduling.

#### Set local timezone

This node sets the local timezone for date/time conversions. It ensures that date/time calculations are performed accurately based on the specified timezone.

#### Set Working Hours

This node sets the working hours start and end times. It defines the start and end times of the working hours to be considered for scheduling.

## Notification or Output
Finally, send notifications or generate output based on the calculated availability.
