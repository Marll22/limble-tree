# Samsara Integration: Configuring New Assets

- **Source URL:** https://help.limblecmms.com/en/articles/13674560-samsara-integration-configuring-new-assets
- **Source Type:** Official Vendor
- **Format:** HTML (extracted Markdown)
- **Retrieved:** 2026-12-23

---

# Overview

This article covers how to configure a new Limble asset after the Samsara integration is already set up . Once the integration is connected, asset setup is intentionally simple. You only need to add one field to the asset, and Limble will automatically populate the rest.

# Table of Contents

Prerequisites

Configuring a New Asset

Retiring an Asset and Reusing Gateways

Results

# Prerequisites

- An active Samsara integration enabled and connected in your Limble account
  An active Samsara integration enabled and connected in your Limble account

- A Limble asset with a Samsara Sensor installed Access to the asset's specific Gateway Serial
  A Limble asset with a Samsara Sensor installed

- Access to the asset's specific Gateway Serial
  Access to the asset's specific Gateway Serial

#### ⚠️ Important: Each Samsara Gateway Serial can only be used once. Duplicate gateway serials will cause syncing issues.

# Configuring a New Asset

Follow these steps to connect a new asset to Samsara. ​

## Step 1: Create or Open the Asset

- Navigate to your Assets in Limble.
  Navigate to your Assets in Limble.

- Create a new asset or open an existing one that has not yet been connected to Samsara.
  Create a new asset or open an existing one that has not yet been connected to Samsara.

## Step 2: Add the Gateway Serial

- Add the custom field labeled Samsara: Gateway Serial .
  Add the custom field labeled Samsara: Gateway Serial .

- Enter the exact Gateway Serial from Samsara. ℹ️ Important: The value must include dashes (e.g., HABC-123-XYZ ), but must be plain text — do not enter it as a hyperlink or include any HTML elements . For best results, right-click and choose “Paste as Plain Text," "Paste and Match Style," or use one of the following keyboard shortcuts: Windows/PC: Control + Shift + V Mac: Command + Shift + V
  Enter the exact Gateway Serial from Samsara. ℹ️ Important: The value must include dashes (e.g., HABC-123-XYZ ), but must be plain text — do not enter it as a hyperlink or include any HTML elements . For best results, right-click and choose “Paste as Plain Text," "Paste and Match Style," or use one of the following keyboard shortcuts:

- Windows/PC: Control + Shift + V
  Windows/PC: Control + Shift + V

- Mac: Command + Shift + V
  Mac: Command + Shift + V

✅ This is the only field you should manually fill in . 🚫 Do not manually add, enter values into, or edit any other Samsara fields. The integration manages these values to keep data accurate.

Once the Gateway Serial is added:

- Limble will automatically retrieve the associated Samsara Vehicle ID .
  Limble will automatically retrieve the associated Samsara Vehicle ID .

- Additional Samsara-related fields will be populated by the integration.
  Additional Samsara-related fields will be populated by the integration.

- Ongoing data sync will occur without any further configuration.
  Ongoing data sync will occur without any further configuration.

# Retiring Assets and Reusing Gateways

If a vehicle or asset is being retired and its Samsara gateway will be reused, cleanup is required first .

Before assigning the gateway to a new asset:

- Open the retired asset in Limble.
  Open the retired asset in Limble.

- Remove the following values: Samsara: Gateway Serial Samsara: Vehicle ID ​ ​\*\*Previous values can still be viewed in the asset field history after the fields are cleared, or manually entered into the asset log if you plan to remove the fields entirely.
  Remove the following values:

- Samsara: Gateway Serial
  Samsara: Gateway Serial

- Samsara: Vehicle ID ​ ​**Previous values can still be viewed in the asset field history after the fields are cleared, or manually entered into the asset log if you plan to remove the fields entirely.
  Samsara: Vehicle ID ​ ​**Previous values can still be viewed in the asset field history after the fields are cleared, or manually entered into the asset log if you plan to remove the fields entirely.

This ensures the gateway is fully released and can be safely reused on another asset.

#### ⚠️ Skipping this step may cause the new asset to fail syncing or inherit incorrect vehicle data.

# Results

Once saved, your asset will begin syncing with Samsara automatically 🎉 If the vehicle data doesn’t populate after saving, confirm the serial is unique and correctly formatted.

Related Articles

Samsara Integration: User Setup Guide

Still don’t see what you’re looking for? Check out our YouTube channel for more tips and tricks! You can also reach out to us anytime at support@limblecmms.com .
