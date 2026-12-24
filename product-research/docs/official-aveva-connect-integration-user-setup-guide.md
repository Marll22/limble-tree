# AVEVA CONNECT Integration: User Setup Guide

- **Source URL:** https://help.limblecmms.com/en/articles/13893121-aveva-connect-integration-user-setup-guide
- **Source Type:** Official Vendor
- **Format:** HTML (extracted Markdown)
- **Retrieved:** 2026-12-23

---

# Overview

This guide walks you through the process of implementing the integration between Limble and AVEVA Connect Data Hub. This integration automates the synchronization of sensor data from AVEVA streams into Limble asset custom fields.

The AVEVA Connect integration supports the following features:

- Initial Data Sync : When the integration is first deployed, it automatically pulls the latest sensor reading from AVEVA for every mapped asset and populates it in Limble.
  Initial Data Sync : When the integration is first deployed, it automatically pulls the latest sensor reading from AVEVA for every mapped asset and populates it in Limble.

- Ongoing Data Sync : Automatically polls AVEVA Data Hub every 30 minutes for updated sensor readings and syncs them into Limble. Only changed values are written, keeping field history clean.
  Ongoing Data Sync : Automatically polls AVEVA Data Hub every 30 minutes for updated sensor readings and syncs them into Limble. Only changed values are written, keeping field history clean.

- Auto-Field Creation : If an asset has a Stream ID but is missing the sensor value field, the integration automatically creates and attaches it.
  Auto-Field Creation : If an asset has a Stream ID but is missing the sensor value field, the integration automatically creates and attaches it.

- Multiple Measurements : Sync more than one measurement type per asset (e.g., Wind Speed and Temperature) by adding additional measurements during setup.
  Multiple Measurements : Sync more than one measurement type per asset (e.g., Wind Speed and Temperature) by adding additional measurements during setup.

# Table of Contents

Prerequisites

Step 1: Create a Client in AVEVA Data Hub

Step 2: Locate Your Tenant ID and Namespace ID

Step 3: Activate the AVEVA Connect Integration in Limble

Step 4: Verify or Create Stream ID Custom Fields in Limble

Step 5: Connect AVEVA Streams with Limble Assets

Results

# Prerequisites

- An active AVEVA Connect account with access to Data Hub
  An active AVEVA Connect account with access to Data Hub

- At least one stream with data in AVEVA Data Hub
  At least one stream with data in AVEVA Data Hub

- Admin access in AVEVA Connect, Super User access in Limble
  Admin access in AVEVA Connect, Super User access in Limble

# Step 1: Create a Client in AVEVA Data Hub

- Log into your AVEVA Data Hub portal and go to Security > Clients .
  Log into your AVEVA Data Hub portal and go to Security > Clients .

- Click "Add Client."
  Click "Add Client."

- Give the client a descriptive name (e.g., Limble Integration ).
  Give the client a descriptive name (e.g., Limble Integration ).

- Set the Token Lifetime to 3600 (default).
  Set the Token Lifetime to 3600 (default).

- Under Tenant Roles , check Tenant Member at minimum. ​
  Under Tenant Roles , check Tenant Member at minimum. ​

- Click "Next."
  Click "Next."

- Set an optional description and configure the expiration date. The integration will refresh the secret upon expiration. ​
  Set an optional description and configure the expiration date. The integration will refresh the secret upon expiration. ​

- Click "Save."
  Click "Save."

- After saving, copy the Client ID and Client Secret . You will need both to complete your setup in Limble's Integration Center (Step 3). ​ Important: The Client Secret is only shown once when the client is created. Copy it immediately and store it securely. If you lose it, you'll need to generate a new secret.
  After saving, copy the Client ID and Client Secret . You will need both to complete your setup in Limble's Integration Center (Step 3). ​

Important: The Client Secret is only shown once when the client is created. Copy it immediately and store it securely. If you lose it, you'll need to generate a new secret.

# Step 2: Locate Your Tenant ID and Namespace ID

You will need two identifiers from AVEVA Data Hub:

- Tenant ID : In the Data Services portal, navigate to your tenant settings or profile. Copy the Tenant ID value. If your tenant ID is not shown in settings, it can also be found in your URL while in Data Services . ​ ​ https://datahub.connect.aveva.com/tenant/<TENANT ID>/details Your Tenant ID will look something like this: ​ a123456f-789c-0123-45b6-7c00b890123c
  Tenant ID :

- In the Data Services portal, navigate to your tenant settings or profile.
  In the Data Services portal, navigate to your tenant settings or profile.

- Copy the Tenant ID value. If your tenant ID is not shown in settings, it can also be found in your URL while in Data Services . ​ ​ https://datahub.connect.aveva.com/tenant/<TENANT ID>/details Your Tenant ID will look something like this: ​ a123456f-789c-0123-45b6-7c00b890123c
  Copy the Tenant ID value.

- If your tenant ID is not shown in settings, it can also be found in your URL while in Data Services . ​ ​ https://datahub.connect.aveva.com/tenant/<TENANT ID>/details Your Tenant ID will look something like this: ​ a123456f-789c-0123-45b6-7c00b890123c
  If your tenant ID is not shown in settings, it can also be found in your URL while in Data Services . ​ ​ https://datahub.connect.aveva.com/tenant/<TENANT ID>/details

- Your Tenant ID will look something like this: ​ a123456f-789c-0123-45b6-7c00b890123c
  Your Tenant ID will look something like this: ​ a123456f-789c-0123-45b6-7c00b890123c

- Namespace ID : In the Data Services portal, select the Namespace where your data streams are located. ​ Copy the Namespace ID . ​ ​
  Namespace ID :

- In the Data Services portal, select the Namespace where your data streams are located. ​
  In the Data Services portal, select the Namespace where your data streams are located. ​

- Copy the Namespace ID . ​ ​
  Copy the Namespace ID . ​

- Store these values securely to be used in Step 3.
  Store these values securely to be used in Step 3.

# Step 3: Activate the AVEVA Connect Integration in Limble

- Log into your Limble account and go to Settings > Integration Center .
  Log into your Limble account and go to Settings > Integration Center .

- In the Integrations Marketplace, open AVEVA CONNECT and select "Reconfigure." ​ The configuration guide will open. ​
  In the Integrations Marketplace, open AVEVA CONNECT and select "Reconfigure." ​

The configuration guide will open. ​

- Fill out the Connections page: The Token URL is pre-filled. Only change if your AVEVA region differs ( see note below ). Enter the Client ID and Client Secret obtained in Step 1. ​ \*\*No additional Headers are required. ​ Click "Connect" to authenticate. You'll see the following after a successful authentication. Close the tab and return to the Configuration Guide. ​ Click "Next."
  Fill out the Connections page:

- The Token URL is pre-filled. Only change if your AVEVA region differs ( see note below ).
  The Token URL is pre-filled. Only change if your AVEVA region differs ( see note below ).

- Enter the Client ID and Client Secret obtained in Step 1. ​ \*\*No additional Headers are required. ​
  Enter the Client ID and Client Secret obtained in Step 1. ​

\*\*No additional Headers are required. ​

- Click "Connect" to authenticate. You'll see the following after a successful authentication. Close the tab and return to the Configuration Guide. ​
  Click "Connect" to authenticate. You'll see the following after a successful authentication. Close the tab and return to the Configuration Guide. ​

- Click "Next."
  Click "Next."

- Fill out the Configuration Page : The AVEVA Base URL (avevaBaseUrl) is pre-filled. Only change if your data is hosted in a different region ( see note below , will match any changes you made to the Token URL in the previous step). ​ Fill in the Tenant ID and Namespace ID gathered in Step 2. ​ Enter "What do you want to measure?" — this is the name of the measurement you want to sync (e.g., Wind Speed , Temperature , Suction Pressure ). The integration uses this to automatically name both fields it manages: Stream ID field: CONNECT Stream ID: <your measurement name> — the text field where you enter the AVEVA stream ID on each asset. Sensor value field: <your measurement name> — the numeric field the integration keeps updated with the latest reading. ​ ​ ​ Locations to create fields at (Optional): Select locations where you want the integration to automatically create these fields on deploy. You can choose specific locations or select "Create Fields at All Locations." ​ 📝 Skip this step if your fields already exist, or if you prefer to create them manually. ​ Additional Measurements (Optional): If you need to sync more than one type of measurement per asset (e.g., both Wind Speed and Temperature), add them here. Each measurement name will get its own pair of fields using the same naming convention. ​ ​ ​
  Fill out the Configuration Page :

- The AVEVA Base URL (avevaBaseUrl) is pre-filled. Only change if your data is hosted in a different region ( see note below , will match any changes you made to the Token URL in the previous step). ​
  The AVEVA Base URL (avevaBaseUrl) is pre-filled. Only change if your data is hosted in a different region ( see note below , will match any changes you made to the Token URL in the previous step). ​

- Fill in the Tenant ID and Namespace ID gathered in Step 2. ​
  Fill in the Tenant ID and Namespace ID gathered in Step 2. ​

- Enter "What do you want to measure?" — this is the name of the measurement you want to sync (e.g., Wind Speed , Temperature , Suction Pressure ). The integration uses this to automatically name both fields it manages: Stream ID field: CONNECT Stream ID: <your measurement name> — the text field where you enter the AVEVA stream ID on each asset. Sensor value field: <your measurement name> — the numeric field the integration keeps updated with the latest reading. ​ ​ ​
  Enter "What do you want to measure?" — this is the name of the measurement you want to sync (e.g., Wind Speed , Temperature , Suction Pressure ). The integration uses this to automatically name both fields it manages:

- Stream ID field: CONNECT Stream ID: <your measurement name> — the text field where you enter the AVEVA stream ID on each asset.
  Stream ID field: CONNECT Stream ID: <your measurement name> — the text field where you enter the AVEVA stream ID on each asset.

- Sensor value field: <your measurement name> — the numeric field the integration keeps updated with the latest reading. ​ ​ ​
  Sensor value field: <your measurement name> — the numeric field the integration keeps updated with the latest reading. ​ ​

- Locations to create fields at (Optional): Select locations where you want the integration to automatically create these fields on deploy. You can choose specific locations or select "Create Fields at All Locations." ​ 📝 Skip this step if your fields already exist, or if you prefer to create them manually. ​
  Locations to create fields at (Optional): Select locations where you want the integration to automatically create these fields on deploy. You can choose specific locations or select "Create Fields at All Locations." ​ 📝 Skip this step if your fields already exist, or if you prefer to create them manually. ​

- Additional Measurements (Optional): If you need to sync more than one type of measurement per asset (e.g., both Wind Speed and Temperature), add them here. Each measurement name will get its own pair of fields using the same naming convention. ​ ​ ​
  Additional Measurements (Optional): If you need to sync more than one type of measurement per asset (e.g., both Wind Speed and Temperature), add them here. Each measurement name will get its own pair of fields using the same naming convention. ​ ​

- Select "Finish" to deploy the integration.
  Select "Finish" to deploy the integration.

If Assets already have a Stream ID in your configured asset fields, with the exact naming convention mentioned above, the integration will perform an initial sync to update sensor values. Otherwise, continue on to Step 4!

### NOTE: Regional Token URLs:

- U.S. West: https://uswe.datahub.connect.aveva.com/identity/connect/token (default)
  U.S. West: https://uswe.datahub.connect.aveva.com/identity/connect/token (default)

- North Europe: https://euno.datahub.connect.aveva.com/identity/connect/token
  North Europe: https://euno.datahub.connect.aveva.com/identity/connect/token

- Australia East: https://auea.datahub.connect.aveva.com/identity/connect/token
  Australia East: https://auea.datahub.connect.aveva.com/identity/connect/token

If your AVEVA Base URL is different from the default, update it to match your region as well.

# Step 4: Verify or Create Stream ID Custom Fields in Limble

The integration reads AVEVA stream IDs from a custom Text field on each asset. The field name is based on the measurement name you entered in Step 3.

Field naming:

- Stream ID field: CONNECT Stream ID: <your measurement name> (e.g., CONNECT Stream ID: Wind Speed )
  Stream ID field: CONNECT Stream ID: <your measurement name> (e.g., CONNECT Stream ID: Wind Speed )

- Sensor value field: <your measurement name> (e.g., Wind Speed ) — created automatically by the integration
  Sensor value field: <your measurement name> (e.g., Wind Speed ) — created automatically by the integration

If you selected locations in Step 3: The integration created both field definitions at your selected locations automatically when it deployed. You can skip the manual steps below.

If you skipped location selection or want to add fields manually:

- In Limble , navigate to a location that contains assets you want to monitor.
  In Limble , navigate to a location that contains assets you want to monitor.

- Add a custom field to that location: Name: Must exactly match CONNECT Stream ID: <your measurement name> (e.g., CONNECT Stream ID: Wind Speed ) Type: Text
  Add a custom field to that location:

- Name: Must exactly match CONNECT Stream ID: <your measurement name> (e.g., CONNECT Stream ID: Wind Speed )
  Name: Must exactly match CONNECT Stream ID: <your measurement name> (e.g., CONNECT Stream ID: Wind Speed )

- Type: Text
  Type: Text

- Repeat for each location that has assets you want to monitor. The field only needs to be created once per location — it will then be available on all assets at that location. Tip: Set the field to "Require unique values" to prevent accidentally assigning the same stream to multiple assets.
  Repeat for each location that has assets you want to monitor. The field only needs to be created once per location — it will then be available on all assets at that location.

- Tip: Set the field to "Require unique values" to prevent accidentally assigning the same stream to multiple assets.
  Tip: Set the field to "Require unique values" to prevent accidentally assigning the same stream to multiple assets.

You do not need to manually create the sensor value field. The integration will create and attach it automatically to any asset that has a Stream ID entered but is missing the sensor value field.

# Step 5: Connect AVEVA Streams with Limble Assets

- In AVEVA Data Hub , go to Data Management > Streams .
  In AVEVA Data Hub , go to Data Management > Streams .

- Select a stream and copy its Stream ID (e.g., Tank1.Temperature ).
  Select a stream and copy its Stream ID (e.g., Tank1.Temperature ).

- In Limble , navigate to the matching asset.
  In Limble , navigate to the matching asset.

- Enter the Stream ID into the CONNECT Stream ID: <measurement name> field on the asset. Important: The value must exactly match the Stream ID in AVEVA, including capitalization and any special characters.
  Enter the Stream ID into the CONNECT Stream ID: <measurement name> field on the asset.

- Important: The value must exactly match the Stream ID in AVEVA, including capitalization and any special characters.
  Important: The value must exactly match the Stream ID in AVEVA, including capitalization and any special characters.

- Once entered: The sensor value field will be automatically created on the asset (if it doesn't already exist) during the next sync. Field values will populate within 30 minutes as the ongoing sync runs on its scheduled interval.
  Once entered:

- The sensor value field will be automatically created on the asset (if it doesn't already exist) during the next sync.
  The sensor value field will be automatically created on the asset (if it doesn't already exist) during the next sync.

- Field values will populate within 30 minutes as the ongoing sync runs on its scheduled interval.
  Field values will populate within 30 minutes as the ongoing sync runs on its scheduled interval.

# Results

Once all steps are completed, you're done! Limble will:

- Automatically pull the latest sensor readings from AVEVA Data Hub
  Automatically pull the latest sensor readings from AVEVA Data Hub

- Sync updated values every 30 minutes
  Sync updated values every 30 minutes

- Only update fields when the value has actually changed, keeping your field history clean
  Only update fields when the value has actually changed, keeping your field history clean

- Automatically create missing sensor value fields on assets that have a Stream ID
  Automatically create missing sensor value fields on assets that have a Stream ID

- Support multiple measurements per asset if additional measurements were configured
  Support multiple measurements per asset if additional measurements were configured

If data doesn't appear or values aren't updating, double-check:

- Your Client ID and Client Secret are correct
  Your Client ID and Client Secret are correct

- The Tenant ID and Namespace ID match your AVEVA environment (no trailing spaces)
  The Tenant ID and Namespace ID match your AVEVA environment (no trailing spaces)

- The Stream ID field name in Limble exactly matches CONNECT Stream ID: <measurement name> (case-sensitive)
  The Stream ID field name in Limble exactly matches CONNECT Stream ID: <measurement name> (case-sensitive)

- The Stream ID value on the asset exactly matches the stream name in AVEVA Data Hub (case-sensitive)
  The Stream ID value on the asset exactly matches the stream name in AVEVA Data Hub (case-sensitive)

Related Articles

Still don’t see what you’re looking for? Check out our YouTube channel for more tips and tricks! You can also reach out to us anytime at support@limblecmms.com .
