# Google Calendar Integration: User Setup Guide

- **Source URL:** https://help.limblecmms.com/en/articles/12862908-google-calendar-integration-user-setup-guide
- **Source Type:** Official Vendor
- **Format:** HTML (extracted Markdown)
- **Retrieved:** 2026-12-23

---

# Overview

This guide walks you through the process of implementing the integration between Limble and Google Calendar. This integration automates calendar event creation from open Limble tasks.

This integration supports the following features:

- Event Creation: When a task is generated in Limble, an event is automatically created in the connected Google calendar.
  Event Creation: When a task is generated in Limble, an event is automatically created in the connected Google calendar.

- Event Sync: When a task's due date is updated, the calendar event is adjusted to reflect the new date/time.
  Event Sync: When a task's due date is updated, the calendar event is adjusted to reflect the new date/time.

- Event Deletion: When a task is deleted from Limble, the event is also deleted from the Google calendar.
  Event Deletion: When a task is deleted from Limble, the event is also deleted from the Google calendar.

- Event Completion: When a task is completed, the event is removed from the Google calendar to ensure your calendar is clear and up-to-date!
  Event Completion: When a task is completed, the event is removed from the Google calendar to ensure your calendar is clear and up-to-date!

This integration does not support changes from Google Calendar back to Limble, it only works in one direction.

(Note: at this time, tasks created prior to the integration will not create calendar events. This is in development for future release.)

# Table of Contents

Prerequisites

Step 1: Locate Your Google Calendar ID

Step 2: Activate Google Calendar Integration with Limble

Results

# Prerequisites

- Access to Limble as a Super User
  Access to Limble as a Super User

- In Limble, a default API key must be created prior to setting up this integration
  In Limble, a default API key must be created prior to setting up this integration

- A Google account with access to Google Calendar
  A Google account with access to Google Calendar

- An optional calendar for tasks separate from your main calendar To do this, select the plus sign next to Other calendars . ​ Then, click “ Create new calendar.” ​
  An optional calendar for tasks separate from your main calendar

- To do this, select the plus sign next to Other calendars . ​
  To do this, select the plus sign next to Other calendars . ​

- Then, click “ Create new calendar.” ​
  Then, click “ Create new calendar.” ​

# Step 1: Locate your Google Calendar I D

- In Google Calendar, navigate to the Settings Menu > Settings
  In Google Calendar, navigate to the Settings Menu > Settings

- Under “ Settings for my calendars ,” select which calendar will host your Limble task events.
  Under “ Settings for my calendars ,” select which calendar will host your Limble task events.

- From the list, select “ Integrate calendar.” ​
  From the list, select “ Integrate calendar.” ​

- Copy the Calendar ID to use in step 2. ​
  Copy the Calendar ID to use in step 2. ​

(Note: if using your main calendar, the Calendar ID may be your email address.)

# Step 2: Activate Google Calendar Integration in Limble

- Log into your Limble account and go to Settings > Integration Center .
  Log into your Limble account and go to Settings > Integration Center .

- In the Integrations Marketplace, open Google Calendar. Then, select “ Reconfigure .” ​
  In the Integrations Marketplace, open Google Calendar. Then, select “ Reconfigure .” ​

- In the new window, you’ll begin configuring the integration by connecting your calendar. Click “Connect” to log in to your Google account. ​
  In the new window, you’ll begin configuring the integration by connecting your calendar. Click “Connect” to log in to your Google account. ​

- Sign in with your Google credentials and authorize Limble to access your calendar. A green dot will appear to show that the calendar is connected. ​
  Sign in with your Google credentials and authorize Limble to access your calendar.

- A green dot will appear to show that the calendar is connected. ​
  A green dot will appear to show that the calendar is connected. ​

- Once the calendar is connected, click “ Next.”
  Once the calendar is connected, click “ Next.”

- Paste your Calendar ID from step 1 into the text field. ​
  Paste your Calendar ID from step 1 into the text field. ​

- Select “Finish.” You will see a green checkmark on your Google Calendar tile in the Integration Center Marketplace. ​
  Select “Finish.” You will see a green checkmark on your Google Calendar tile in the Integration Center Marketplace. ​

- Staying in Limble, navigate to Settings > Configuration > Webhooks. Under the Task Webhook Endpoint, a new webhook is automatically created once the integration is configured. ​ ​ Do not remove or change this webhook. Doing so will break the integration. ​
  Staying in Limble, navigate to Settings > Configuration > Webhooks.

Under the Task Webhook Endpoint, a new webhook is automatically created once the integration is configured. ​ ​ Do not remove or change this webhook. Doing so will break the integration. ​

# Results

Once all steps are completed, you’re done! Limble will:

- Sync new tasks to your calendar as a 1-hour event on the task’s due date
  Sync new tasks to your calendar as a 1-hour event on the task’s due date

- Sync changes automatically
  Sync changes automatically

Related Articles

Managing API Keys in Limble

Still don’t see what you’re looking for? Check out our YouTube channel for more tips and tricks! You can also reach out to us anytime at support@limblecmms.com .
