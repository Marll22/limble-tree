# Samsara Integration: User Setup Guide

- **Source URL:** https://help.limblecmms.com/en/articles/12713187-samsara-integration-user-setup-guide
- **Source Type:** Official Vendor
- **Format:** HTML (extracted Markdown)
- **Retrieved:** 2026-12-23

---

# Overview

This guide walks you through the process of implementing standard integration scenarios between Limble and Samsara. These scenarios automate data synchronization and maintenance task creation between the two systems.

The Samara integration supports the following features:

- Asset Sync : When a Limble asset is populated with a Samsara Gateway Serial, it automatically pulls asset data (such as VIN, Make, Model, Mileage, and Engine Hours) from Samsara.
  Asset Sync : When a Limble asset is populated with a Samsara Gateway Serial, it automatically pulls asset data (such as VIN, Make, Model, Mileage, and Engine Hours) from Samsara.

- Ongoing Data Sync : Automatically polls Samsara for updated asset data and syncs it daily into Limble.
  Ongoing Data Sync : Automatically polls Samsara for updated asset data and syncs it daily into Limble.

- DVIR : Listens for Samsara DVIR defects. When detected, creates work orders in Limble tied to the appropriate asset.
  DVIR : Listens for Samsara DVIR defects. When detected, creates work orders in Limble tied to the appropriate asset.

(Note: this guide assumes no previous Samsara integrations exist in your Limble account.)

# Table of Contents

Prerequisites

Step 1: Create a Samsara API Token ​ Step 2: Activate Samsara Integration in Limble

Step 3: Create a Webhook in Samsara ​ Step 4: Connect Samsara Assets with Limble

Step 5: Create a DVIR Team in Limble

Results

# Prerequisites

- An active Samsara Cloud Account
  An active Samsara Cloud Account

- At least one Limble asset with a Samsara Sensor installed
  At least one Limble asset with a Samsara Sensor installed

- Admin access in Samsara, Super User access in Limble
  Admin access in Samsara, Super User access in Limble

# Step 1: Create a Samsara API Token

- Log into your Samsara dashboard and go to Settings > API Tokens .
  Log into your Samsara dashboard and go to Settings > API Tokens .

- Click " Add an API Token ."
  Click " Add an API Token ."

- Use the name format: ​ Samsara: {Org Name} <> Limble Samsara: – Indicates the integration originates from Samsara {Org Name} – Replace this with your organization's name (e.g., Acme Inc ) <> – A visual symbol meaning "connected to" or "integrated with" Limble – Indicates the integration connects to Limble
  Use the name format: ​ Samsara: {Org Name} <> Limble

- Samsara: – Indicates the integration originates from Samsara
  Samsara: – Indicates the integration originates from Samsara

- {Org Name} – Replace this with your organization's name (e.g., Acme Inc )
  {Org Name} – Replace this with your organization's name (e.g., Acme Inc )

- <> – A visual symbol meaning "connected to" or "integrated with"
  <> – A visual symbol meaning "connected to" or "integrated with"

- Limble – Indicates the integration connects to Limble
  Limble – Indicates the integration connects to Limble

- Under Scopes , add: Read - All Scopes Write - All Scopes
  Under Scopes , add:

- Read - All Scopes
  Read - All Scopes

- Write - All Scopes
  Write - All Scopes

- Click " Save ."
  Click " Save ."

- After saving, copy the API token (starts with samsara*api*... ). You will use this to complete your setup in Limble’s Integration Center.
  After saving, copy the API token (starts with samsara*api*... ). You will use this to complete your setup in Limble’s Integration Center.

# Step 2: Activate Samsara Integration in Limble

- Log into your Limble account and go to Settings > Integration Center.
  Log into your Limble account and go to Settings > Integration Center.

- In the Integrations Marketplace, open Samsara and select " Reconfigure."
  In the Integrations Marketplace, open Samsara and select " Reconfigure."

- In the new window, you'll begin configuring the integration. Under the listed steps, there are two fields that need to be configured: API Key and Limble User Email Paste your Samsara API token into the API Key field. Enter the primary Limble user’s email address into the Limble User Email (Samsara DVIR) field. (Note: this must match the email address in the Limble user profile.)
  In the new window, you'll begin configuring the integration. Under the listed steps, there are two fields that need to be configured: API Key and Limble User Email

- Paste your Samsara API token into the API Key field.
  Paste your Samsara API token into the API Key field.

- Enter the primary Limble user’s email address into the Limble User Email (Samsara DVIR) field. (Note: this must match the email address in the Limble user profile.)
  Enter the primary Limble user’s email address into the Limble User Email (Samsara DVIR) field.

(Note: this must match the email address in the Limble user profile.)

- Select " Next."
  Select " Next."

- On the Trigger Details step, copy the provided URL. You’ll use this in step 3 to create your Samsara Webhook.
  On the Trigger Details step, copy the provided URL. You’ll use this in step 3 to create your Samsara Webhook.

- Select " Finish."
  Select " Finish."

Note: Asset, Asset Field, and Task Endpoint Webhooks are automatically created and stored in Settings > Configuration > Webhooks .

Do note remove or change these webhooks. Doing so will break the integration.

# Step 3: Create a Webhook in Samsara

- In Samsara , go to Settings > Webhooks .
  In Samsara , go to Settings > Webhooks .

- Click " Add Webhook."
  Click " Add Webhook."

- Use the name: Limble .
  Use the name: Limble .

- In the Payload URL field, paste the Samsara DVIR/Fault/Vehicle Update > Limble URL from your Limble Integration center.
  In the Payload URL field, paste the Samsara DVIR/Fault/Vehicle Update > Limble URL from your Limble Integration center.

- Under Event Subscriptions, choose “VehicleUpdated” and “DVIRSubmitted”.
  Under Event Subscriptions, choose “VehicleUpdated” and “DVIRSubmitted”.

- Click " Save ."
  Click " Save ."

- Refresh the page and confirm the webhook appears.
  Refresh the page and confirm the webhook appears.

# Step 4: Connect Samsara Assets with Limble

- In Samsara , go to the Assets tab.
  In Samsara , go to the Assets tab.

- Select an asset and locate its Gateway Serial (format: XXXX-XXX-XXX ).
  Select an asset and locate its Gateway Serial (format: XXXX-XXX-XXX ).

- In Limble , find or create a matching asset.
  In Limble , find or create a matching asset.

- Add a custom field : Name: Samsara: Gateway Serial Type: Text
  Add a custom field :

- Name: Samsara: Gateway Serial
  Name: Samsara: Gateway Serial

- Type: Text
  Type: Text

- Access the field's settings and select Require Values to Be Unique. _ This prevents the serial from being added to multiple assets, which will cause issues as only one asset will be updated per serial. ​ ​
  Access the field's settings and select Require Values to Be Unique. _ This prevents the serial from being added to multiple assets, which will cause issues as only one asset will be updated per serial. ​

- Enter the Gateway Serial into this custom field. Important: The value must include dashes (e.g., HABC-123-XYZ ), but must be plain text — do not enter it as a hyperlink or include any HTML elements . For best results, right-click and choose “Paste as Plain Text," "Paste and Match Style," or use one of the following keyboard shortcuts: Windows/PC: Control + Shift + V Mac: Command + Shift + V
  Enter the Gateway Serial into this custom field.

- Important: The value must include dashes (e.g., HABC-123-XYZ ), but must be plain text — do not enter it as a hyperlink or include any HTML elements . For best results, right-click and choose “Paste as Plain Text," "Paste and Match Style," or use one of the following keyboard shortcuts: Windows/PC: Control + Shift + V Mac: Command + Shift + V
  Important: The value must include dashes (e.g., HABC-123-XYZ ), but must be plain text — do not enter it as a hyperlink or include any HTML elements . For best results, right-click and choose “Paste as Plain Text," "Paste and Match Style," or use one of the following keyboard shortcuts:

- Windows/PC: Control + Shift + V
  Windows/PC: Control + Shift + V

- Mac: Command + Shift + V
  Mac: Command + Shift + V

- Once entered: The Samsara-related field names (e.g., Samsara: Odometer Mileage, Samsara: Engine Hours, VIN, Make, and Model) will appear in the asset's custom fields within a few minutes. You may need to refresh the page to see them. Field values , however, may take up to 24 hours to populate, as data synchronization runs once per day.
  Once entered:

- The Samsara-related field names (e.g., Samsara: Odometer Mileage, Samsara: Engine Hours, VIN, Make, and Model) will appear in the asset's custom fields within a few minutes. You may need to refresh the page to see them.
  The Samsara-related field names (e.g., Samsara: Odometer Mileage, Samsara: Engine Hours, VIN, Make, and Model) will appear in the asset's custom fields within a few minutes. You may need to refresh the page to see them.

- Field values , however, may take up to 24 hours to populate, as data synchronization runs once per day.
  Field values , however, may take up to 24 hours to populate, as data synchronization runs once per day.

- The “Samsara: Gateway Serial” custom field needs to be created once per location.
  The “Samsara: Gateway Serial” custom field needs to be created once per location.

# Step 5: Create a DVIR Team in Limble

- In Limble , navigate to Teams and create a new team including 'Samsara DVIR' in the name.
  In Limble , navigate to Teams and create a new team including 'Samsara DVIR' in the name.

- Add all users who should be notified of DVIR Defects or Fault Codes.
  Add all users who should be notified of DVIR Defects or Fault Codes.

- These users will be automatically assigned to work orders created by the Samsara integration.
  These users will be automatically assigned to work orders created by the Samsara integration.

- The DVIR Team needs to be created in each location work orders will be populated, otherwise the integration will automatically assign work orders to the Manager role in that location.
  The DVIR Team needs to be created in each location work orders will be populated, otherwise the integration will automatically assign work orders to the Manager role in that location.

# Results

Once all steps are completed, you're done! Limble will:

- Enrich your Limble assets with live Samsara data
  Enrich your Limble assets with live Samsara data

- Sync changes automatically
  Sync changes automatically

- Create work orders in response to real-world vehicle issues
  Create work orders in response to real-world vehicle issues

If data doesn't appear or work orders aren't being created, double-check your API token, webhook URL, and asset serials.

Related Articles

Still don’t see what you’re looking for? Check out our YouTube channel for more tips and tricks! You can also reach out to us anytime at support@limblecmms.com .
