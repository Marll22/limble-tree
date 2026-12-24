# Monnit Sensor Integration: User Setup Guide

- **Source URL:** https://help.limblecmms.com/en/articles/13619083-monnit-sensor-integration-user-setup-guide
- **Source Type:** Official Vendor
- **Format:** HTML (extracted Markdown)
- **Retrieved:** 2026-12-23

---

# Overview

Limble offers an integration with Monnit Sensors that allows you to automatically collect real-time sensor data directly within Limble. Once connected, Limble listens for sensor updates from Monnit and updates the corresponding asset fields with the latest readings.

This integration can be used on any Limble asset where sensor data is needed, and it enables you to trigger automated maintenance tasks based on sensor thresholds you define.

# Table of Contents

Prerequisites

Step 1: Get Your Limble API Credentials ​ Step 2: Create a Monnit Data Webhook

Step 3: Create and Submit an Auth Token ​ Step 4: Link Monnit Sensors to Limble Assets

Results

# Prerequisites

To successfully complete the integration, you’ll need:

- Active Monnit sensors installed and associated with your Monnit assets
  Active Monnit sensors installed and associated with your Monnit assets

- A Premier subscription with Monnit
  A Premier subscription with Monnit

- Monnit admin access
  Monnit admin access

- Limble superuser access ​
  Limble superuser access ​

# Step 1: Get Your Limble API Credentials

Monnit uses your Limble API credentials to securely send sensor data to your account.

- In Limble, navigate to Settings > Configuration > API Keys ​
  In Limble, navigate to Settings > Configuration > API Keys ​

- Select Add to create a new set of API keys for your integration.
  Select Add to create a new set of API keys for your integration.

- Save both the clientID and clientSecret — you’ll need them in the next step ​
  Save both the clientID and clientSecret — you’ll need them in the next step ​

# Step 2: Create a Monnit Data Webhook

This webhook allows Monnit to send sensor updates to Limble.

- Log in to your Monnit account
  Log in to your Monnit account

- Navigate to Account → API → Data Webhook
  Navigate to Account → API → Data Webhook

- Click Configure Webhook
  Click Configure Webhook

- Create a new Data Webhook with the following settings: ​ ​ Webhook Configuration ​ Base URL: https://api.limblecmms.com/imonnit Send Gateway Message: Only with sensor messages Authentication Type: Basic Username: Your Limble clientID from step 1 Password: Your Limble clientSecret from step 1 ​
  Create a new Data Webhook with the following settings: ​ ​ Webhook Configuration ​

- Base URL: https://api.limblecmms.com/imonnit
  Base URL: https://api.limblecmms.com/imonnit

- Send Gateway Message: Only with sensor messages
  Send Gateway Message: Only with sensor messages

- Authentication Type: Basic
  Authentication Type: Basic

- Username: Your Limble clientID from step 1
  Username: Your Limble clientID from step 1

- Password: Your Limble clientSecret from step 1 ​
  Password: Your Limble clientSecret from step 1 ​

- Click Save
  Click Save

# Step 3: Create and Submit an Auth Token

Limble uses an authentication token to securely associate your Monnit account with Limble.

- Go to an online Base64 encoding tool (like Base64 Encode and Decode - Online )
  Go to an online Base64 encoding tool (like Base64 Encode and Decode - Online )

- Add your Monnit username and password in the encode textbox. The format of encoding MUST be using your actual iMonnit credentials with a “:” separating them without spaces: [iMonnit Username]:[iMonnit Password] Example: Company:Abcd1234
  Add your Monnit username and password in the encode textbox.

- The format of encoding MUST be using your actual iMonnit credentials with a “:” separating them without spaces: [iMonnit Username]:[iMonnit Password] Example: Company:Abcd1234
  The format of encoding MUST be using your actual iMonnit credentials with a “:” separating them without spaces:

- [iMonnit Username]:[iMonnit Password]
  [iMonnit Username]:[iMonnit Password]

- Example: Company:Abcd1234
  Example: Company:Abcd1234

- Click Encode . ​ ​
  Click Encode . ​

- Send the encoded result (your auth token) to your Limble contact. The Limble Integrations team will use it to set up your integration.
  Send the encoded result (your auth token) to your Limble contact. The Limble Integrations team will use it to set up your integration.

- Your Limble contact will alert you when the integration is enabled on your account.
  Your Limble contact will alert you when the integration is enabled on your account.

# Step 4: Link Monnit Sensors to Limble Assets

Once the webhook and auth token are in place, you can begin attaching sensors to assets in Limble.

- Open the Asset you want to connect to a sensor
  Open the Asset you want to connect to a sensor

- Create a custom asset field : Field type must be number-based
  Create a custom asset field :

- Field type must be number-based
  Field type must be number-based

- Hover over the field you just added, three icons will appear on the right-hand side.
  Hover over the field you just added, three icons will appear on the right-hand side.

- Click the 🛜 Attach or Configure a Sensor icon . ​
  Click the 🛜 Attach or Configure a Sensor icon . ​

- Select the Monnit sensor you want to associate with that field
  Select the Monnit sensor you want to associate with that field

- Repeat these steps for any additional assets or sensors.
  Repeat these steps for any additional assets or sensors.

# Results

Once all steps are completed, you're done! Limble will:

- Enrich your Limble assets with live Monnit sensor data
  Enrich your Limble assets with live Monnit sensor data

- Automatically sync sensor readings in real time
  Automatically sync sensor readings in real time

- Trigger automated maintenance and work orders based on sensor thresholds you define
  Trigger automated maintenance and work orders based on sensor thresholds you define

Related Articles

Still don’t see what you’re looking for? Check out our YouTube channel for more tips and tricks! You can also reach out to us anytime at support@limblecmms.com .
