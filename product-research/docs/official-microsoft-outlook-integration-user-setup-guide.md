# Microsoft Outlook Integration: User Setup Guide

- **Source URL:** https://help.limblecmms.com/en/articles/12996362-microsoft-outlook-integration-user-setup-guide
- **Source Type:** Official Vendor
- **Format:** HTML (extracted Markdown)
- **Retrieved:** 2026-12-23

---

# Overview

This integration supports the following feature:

- Event Creation: When a task is generated in Limble, an event is automatically created in the connected Microsoft Outlook calendar.
  Event Creation: When a task is generated in Limble, an event is automatically created in the connected Microsoft Outlook calendar.

- Event Sync: When a task's due date is updated, the calendar event is adjusted to reflect the new date/time.
  Event Sync: When a task's due date is updated, the calendar event is adjusted to reflect the new date/time.

- Event Deletion: When a task is deleted from Limble, the event is also deleted from the Microsoft Outlook calendar.
  Event Deletion: When a task is deleted from Limble, the event is also deleted from the Microsoft Outlook calendar.

- Event Completion: When a task is completed, the event is removed from the Microsoft Outlook calendar to ensure your calendar is clear and up-to-date!
  Event Completion: When a task is completed, the event is removed from the Microsoft Outlook calendar to ensure your calendar is clear and up-to-date!

This integration does not support changes from Microsoft Outlook Calendar back to Limble, it only works in one direction. ​ ​ (Note: at this time, tasks created prior to the integration will not create calendar events. This is in development for future release.)

# Table of Contents

Prerequisites

Step 1: Locate your Microsoft Outlook Calendar Name

Step 2: Activate Microsoft Outlook Integration in Limble

Results

# Prerequisites

- Access to Limble as a Super User
  Access to Limble as a Super User

- In Limble, a default API key must be created prior to setting up this integration
  In Limble, a default API key must be created prior to setting up this integration

- A Microsoft 365 account with access to calendar
  A Microsoft 365 account with access to calendar

# Step 1: Locate your Microsoft Outlook Calendar Name

- In Outlook, copy the name of your calendar. By default, it's named "Calendar."
  In Outlook, copy the name of your calendar. By default, it's named "Calendar."

# Step 2: Activate Microsoft Outlook Integration in Limble

- Log into your Limble account and go to Settings > Integration Center .
  Log into your Limble account and go to Settings > Integration Center .

- In the Integrations Marketplace, open Microsoft Outlook . Then, select "Reconfigure ." ​
  In the Integrations Marketplace, open Microsoft Outlook . Then, select "Reconfigure ." ​

- In the new window, you’ll begin configuring the integration by connecting your calendar. Click “Connect” to log in to your Microsoft account. ​
  In the new window, you’ll begin configuring the integration by connecting your calendar. Click “Connect” to log in to your Microsoft account. ​

- Sign in with your Microsoft credentials and authorize Limble to access your calendar. You may need to request permissions from your admin to authorize the Limble Outlook Integration.
  Sign in with your Microsoft credentials and authorize Limble to access your calendar. You may need to request permissions from your admin to authorize the Limble Outlook Integration.

- Once authorized, green dot will appear to show that the calendar is connected. ​
  Once authorized, green dot will appear to show that the calendar is connected. ​

- Once the calendar is connected, click “ Next.”
  Once the calendar is connected, click “ Next.”

- Paste your Calendar Name from step 1 into the text field. ​
  Paste your Calendar Name from step 1 into the text field. ​

- Select “Finish.” You will see a green checkmark on your Microsoft Outlook tile in the Integration Center Marketplace. ​
  Select “Finish.” You will see a green checkmark on your Microsoft Outlook tile in the Integration Center Marketplace. ​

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
