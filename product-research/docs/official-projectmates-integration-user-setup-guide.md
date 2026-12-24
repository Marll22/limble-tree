# Projectmates Integration: User Setup Guide

- **Source URL:** https://help.limblecmms.com/en/articles/14534960-projectmates-integration-user-setup-guide
- **Source Type:** Official Vendor
- **Format:** HTML (extracted Markdown)
- **Retrieved:** 2026-12-23

---

# Overview

This guide walks you through the process of implementing the integration between Limble and Projectmates. This integration automates capital project request management and asset data synchronization between the two systems.

The Projectmates integration supports the following features:

- Capital Project Requests : When a Limble task is tagged with the Capital Project tag, it automatically creates a project request in Projectmates with the associated location and task details.
  Capital Project Requests : When a Limble task is tagged with the Capital Project tag, it automatically creates a project request in Projectmates with the associated location and task details.

- Request Status Sync : Automatically polls Projectmates for updated request statuses and syncs approvals and rejections back to Limble as tags on the originating task.
  Request Status Sync : Automatically polls Projectmates for updated request statuses and syncs approvals and rejections back to Limble as tags on the originating task.

- Completed Project Import : When a Projectmates project is marked for closeout, the integration imports the project and its planned assets into Limble, including archive links and attachment references.
  Completed Project Import : When a Projectmates project is marked for closeout, the integration imports the project and its planned assets into Limble, including archive links and attachment references.

## Prerequisites

- An active Projectmates account with API access enabled
  An active Projectmates account with API access enabled

- Super User permissions in Limble
  Super User permissions in Limble

## Step 1: Collect Your Projectmates Credentials

Contact your Projectmates administrator to obtain:

- Token URL — the full OAuth token endpoint for your environment, e.g. https://yourcompany.projectmates.com/login/connect/token
  Token URL — the full OAuth token endpoint for your environment, e.g. https://yourcompany.projectmates.com/login/connect/token

- Client ID
  Client ID

- Client Secret
  Client Secret

Make sure the Token URL points to the correct environment (sandbox vs. production). If it points to the wrong environment, the integration may authenticate successfully but appear to do nothing.

## Step 2: Prepare Your Limble Location Data

The integration sends address information to Projectmates when creating project requests. Each Limble location used with this integration must have both address fields populated:

- Address — street address
  Address — street address

- Address 2 — city, state, and postal code
  Address 2 — city, state, and postal code

### Address 2 format

United States (default)

```
City, State, Postal Code
```

Example: Denver, CO, 80202

Outside the United States

Append a fourth segment with the ISO 3166-1 alpha-3 country code:

```
City, State or Province, Postal Code, Country Code
```

Example: Toronto, ON, M5V 2T6, CAN

If the fourth segment is missing or not a valid alpha-3 code, the integration defaults to USA .

## Step 3: Configure the Integration in Limble

- In Limble, go to Settings > Integration Center .
  In Limble, go to Settings > Integration Center .

- Open Projectmates and select Set Up or Reconfigure .
  Open Projectmates and select Set Up or Reconfigure .

- Complete each configuration page as described below.
  Complete each configuration page as described below.

### Connections

Under Projectmates Connection :

- Paste your full Token URL .
  Paste your full Token URL .

- Enter your Client ID .
  Enter your Client ID .

- Enter your Client Secret .
  Enter your Client Secret .

- Do not add any additional Headers .
  Do not add any additional Headers .

- Click Connect to authorize Projectmates access.
  Click Connect to authorize Projectmates access.

### Create Project Request

This page controls which Limble tags drive request creation and status updates. Defaults are provided, but can be updated to fit your workflow:

| Setting | Recommended value |
Setting

Recommended value

| Capital Project Tag | Capital Project Request |
Capital Project Tag

Capital Project Request

| Requested Tag | Requested |
Requested Tag

Requested

| Approved Tag | Approved |
Approved Tag

Approved

| Rejected Tag | Rejected |
Rejected Tag

Rejected

If you want approved requests to automatically create a full project in Projectmates, set Auto Create Project on Approved to Yes and enter your Projectmates License Number .

### Projectmates Archive

This page sets the Limble asset field names used when the integration writes archive and attachment links back to imported assets.

The defaults are fine for most customers:

- Projectmates Archive Field Name: Projectmates Archive
  Projectmates Archive Field Name: Projectmates Archive

- Projectmates Attachment Links Field Name: Projectmates Attachment Links
  Projectmates Attachment Links Field Name: Projectmates Attachment Links

Only change these if your Limble account uses different field names for these values.

### Schedule

Choose how often the integration should poll for updates. This schedule applies to:

- Request status syncs (Approved / Rejected)
  Request status syncs (Approved / Rejected)

- Completed project imports
  Completed project imports

- Archive link updates
  Archive link updates

Project request creation is not controlled by this schedule — it happens in real time when a tag is added to a task.

### Finish

Select Finish to save the configuration. The integration will automatically create any configured tags in Limble and register the webhook needed for real-time request creation.

## Step 4: Set Up Completed Project Import (Optional)

This step is only required if you want completed Projectmates projects imported into Limble as locations and assets.

### Mark a project for import

In Projectmates, set the project's third custom field ( customField3 ) to a value that includes the text Closeout to Limble . The integration checks for this phrase on each scheduled run.

This is the custom field on the project record itself — not on individual asset planning rows.

### Populate asset planning fields

For the imported assets to be useful, fill out the Projectmates asset planning rows using the following field conventions:

| Projectmates planning field | Maps to Limble asset field |
Projectmates planning field

Maps to Limble asset field

| customField1 | Child asset name |
customField1

Child asset name

| customField2 | Group asset name |
customField2

Group asset name

| customField3 | Category |
customField3

Category

| customField4 | Model |
customField4

Model

| customField5 | Make |
customField5

Make

| customField6 | Serial |
customField6

Serial

| customField7 | Purchase Price |
customField7

Purchase Price

| customField8 | Install Date |
customField8

Install Date

The resulting asset hierarchy in Limble will be:

- Root asset — Projectmates project name Group assets — customField2 values Child assets — customField1 values
  Root asset — Projectmates project name

- Group assets — customField2 values Child assets — customField1 values
  Group assets — customField2 values

- Child assets — customField1 values
  Child assets — customField1 values

#### Related Articles

Projectmates Integration Workflow
