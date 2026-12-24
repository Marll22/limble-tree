# QuickBooks Integration: User Setup Guide

- **Source URL:** https://help.limblecmms.com/en/articles/13146370-quickbooks-integration-user-setup-guide
- **Source Type:** Official Vendor
- **Format:** HTML (extracted Markdown)
- **Retrieved:** 2026-12-23

---

# Overview

This guide walks you through the process of implementing a standard integration scenario between Limble and QuickBooks. This scenario automates invoice creation in QuickBooks from a completed task in Limble.

The QuickBooks integration supports the following workflow:

- Invoice Creation : When a Limble task that is associated to a QuickBooks customer is completed, an invoice is created for review in QuickBooks.
  Invoice Creation : When a Limble task that is associated to a QuickBooks customer is completed, an invoice is created for review in QuickBooks.

Note: this integration does not update already created invoices, nor does it automatically send invoices to customers.

# Table of Contents

Prerequisites

Step 1: Activate QuickBooks Integration in Limble

Step 2: Set Up Customers

Step 3: Set Up Parts and Inventory

Results

# Prerequisites

- An active QuickBooks Online Account with Inventory access.
  An active QuickBooks Online Account with Inventory access.

# Step 1: Activate QuickBooks Integration in Limble

- Log into your Limble account and go to Settings > Integration Center.
  Log into your Limble account and go to Settings > Integration Center.

- In the Integrations Marketplace, open QuickBooks and select " Reconfigure."
  In the Integrations Marketplace, open QuickBooks and select " Reconfigure."

- In the new window, you'll connect to your QuickBooks account and select " Finish."
  In the new window, you'll connect to your QuickBooks account and select " Finish."

- A webhook is created for you in Settings > Configuration > Webhooks. This webhook cannot be deleted, as doing so will break your integration. ​
  A webhook is created for you in Settings > Configuration > Webhooks. This webhook cannot be deleted, as doing so will break your integration. ​

# Step 2: Set Up Customers

- I n Limble , create an asset for each QuickBooks Customer The Limble asset name must match the QuickBooks Customer name exactly. ​
  I n Limble , create an asset for each QuickBooks Customer

- The Limble asset name must match the QuickBooks Customer name exactly. ​
  The Limble asset name must match the QuickBooks Customer name exactly. ​

- In Quickbooks , create an inventory item for each customer's associated labor cost. Naming Convention: "[Customer Name] Labor" ​
  In Quickbooks , create an inventory item for each customer's associated labor cost.

- Naming Convention: "[Customer Name] Labor" ​
  Naming Convention: "[Customer Name] Labor" ​

# Step 3: Set Up Parts and Inventory

- In Limble , create a part for each QuickBooks Inventory Item that you expect to be included on an invoice. The Limble part name must match the QuickBooks Inventory Item name exactly. ​ The associated QuickBooks Inventory Items from the example above:
  In Limble , create a part for each QuickBooks Inventory Item that you expect to be included on an invoice.

- The Limble part name must match the QuickBooks Inventory Item name exactly. ​
  The Limble part name must match the QuickBooks Inventory Item name exactly. ​

- The associated QuickBooks Inventory Items from the example above:
  The associated QuickBooks Inventory Items from the example above:

# Results

Once all steps are completed, you're done! Limble will:

- Create invoices when tasks assigned to the Customer asset are completed.
  Create invoices when tasks assigned to the Customer asset are completed.

- Create line items for parts on the task that match with a QuickBooks inventory item.
  Create line items for parts on the task that match with a QuickBooks inventory item.

- Create line item for time spent on Limble task (itemized as "Customer Name Labor" as outlined in Step 2).
  Create line item for time spent on Limble task (itemized as "Customer Name Labor" as outlined in Step 2).

- Map the Invoice ID back to the Limble task's metadata to prevent duplication.
  Map the Invoice ID back to the Limble task's metadata to prevent duplication.

Related Articles

Still don’t see what you’re looking for? Check out our YouTube channel for more tips and tricks! You can also reach out to us anytime at support@limblecmms.com .
