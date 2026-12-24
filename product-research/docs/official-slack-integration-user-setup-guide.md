# Slack Integration: User Setup Guide

- **Source URL:** https://help.limblecmms.com/en/articles/13491336-slack-integration-user-setup-guide
- **Source Type:** Official Vendor
- **Format:** HTML (extracted Markdown)
- **Retrieved:** 2026-12-23

---

# Overview

Stay in the loop without leaving Slack. The Slack integration posts a message to one Slack channel each time a new task is created in Limble.

Each message shows:

- the location name
  the location name

- the task name and number, linked to the task in Limble
  the task name and number, linked to the task in Limble

- the description
  the description

- the asset
  the asset

- the priority
  the priority

- the due date
  the due date

- who the task is assigned to: a user, a team, role-based team or unassigned
  who the task is assigned to: a user, a team, role-based team or unassigned

Selecting the task name opens it in Limble. Anyone who opens the link needs a Limble login with access to that location.

## Prerequisites

- A Slack workspace where you have permission to install apps
  A Slack workspace where you have permission to install apps

- A Slack channel for task notifications
  A Slack channel for task notifications

- Super user permissions in Limble
  Super user permissions in Limble

# Step 1: Activate Slack Integration in Limble Integration Center

- In Limble, go to Settings > Integration Center .
  In Limble, go to Settings > Integration Center .

- In the Integrations Marketplace, find Slack and select Reconfigure . ​ The button says Reconfigure even if you are setting up Slack for the first time.
  In the Integrations Marketplace, find Slack and select Reconfigure . ​ The button says Reconfigure even if you are setting up Slack for the first time.

- In Slack Connection , select Connect . ​ ​
  In Slack Connection , select Connect . ​ ​

- Sign in to Slack if asked, then approve installing the Limble app in your workspace.
  Sign in to Slack if asked, then approve installing the Limble app in your workspace.

- When the success message appears, close the window. ​
  When the success message appears, close the window. ​

- In Slack Channel , enter the channel name exactly as it appears in Slack, without the # . ​ For example, enter maintenance-alerts , not #maintenance-alerts . ​
  In Slack Channel , enter the channel name exactly as it appears in Slack, without the # . ​ For example, enter maintenance-alerts , not #maintenance-alerts . ​

- Select Finish . ​
  Select Finish . ​

Limble automatically creates a task webhook under Settings > Configuration > Webhooks . Do not change or delete it, or the integration stops posting. ​

# Step 2: Add the Limble App to Your Slack Channel

Step 1 installs the Limble app in your workspace. It can only post in channels it has been added to.

- In Slack, open the channel you entered in Step 1.
  In Slack, open the channel you entered in Step 1.

- Send a message that mentions @Limble .
  Send a message that mentions @Limble .

- When Slackbot asks whether to add the app, select Add Them . ​ ​
  When Slackbot asks whether to add the app, select Add Them . ​

# Results

Limble now posts a message in your channel each time a new task is created.

To check it works, create a test task in Limble. A message should appear in the channel within a minute.

## Changing the channel

Do the same if you rename the channel in Slack.

- add the Limble app to the new channel (Step 2)
  add the Limble app to the new channel (Step 2)

- go to Settings > Integration Center > Slack , select Reconfigure , enter the new channel name and select Finish .
  go to Settings > Integration Center > Slack , select Reconfigure , enter the new channel name and select Finish .

## If messages do not appear

| Check | How |
Check

How

| The Limble app is in the channel | In Slack, open the channel details and look for Limble under Integrations . If it is missing, repeat Step 2. |
The Limble app is in the channel

In Slack, open the channel details and look for Limble under Integrations . If it is missing, repeat Step 2.

| The channel name matches | In Settings > Integration Center > Slack , the channel name must match Slack exactly, with no # . |
The channel name matches

In Settings > Integration Center > Slack , the channel name must match Slack exactly, with no # .

| The task webhook is still there | In Settings > Configuration > Webhooks , the task webhook must be present and enabled. |
The task webhook is still there

In Settings > Configuration > Webhooks , the task webhook must be present and enabled.

| An API token exists | In Settings > Configuration > API Settings , a default API token must be generated. |
An API token exists

In Settings > Configuration > API Settings , a default API token must be generated.

| A new task was created | Messages post when a task is first created. Create a new test task to check. |
A new task was created

Messages post when a task is first created. Create a new test task to check.

Still not working? Contact our support team.
