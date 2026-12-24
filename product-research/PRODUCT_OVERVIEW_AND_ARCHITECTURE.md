# Limble CMMS — Product Overview & Architecture

**Target @Marll22 Repository:** `Marll22/limble-tree` (alongside `LimbleConnector`, `limble-mcp`, `LimbleAPIIntegration`)
**Category:** Cloud CMMS for SMB & Mid-Market Industrial / Facility Maintenance
**Primary Industries:** Manufacturing, Facilities, Healthcare/Life Sciences (21 CFR Part 11 edition), Hospitality, Food & Beverage

## 1. Core Architecture & Data Model

Limble CMMS centers everything around a unified **Tasks** engine (Work Orders, Preventive Maintenance, Work Requests, and Inspections are all modeled as Tasks with types, statuses, priorities, and tags) paired with hierarchical Assets, Locations, Parts, and Financial controls.

### Primary Entities (verified from Limble API V2 Postman Documentation)

- **Tasks:** Unified work execution entity covering Work Orders, Preventive Maintenance (PMs), Work Requests, and custom task templates.
- **Assets & Locations:** Multi-site Regions, Locations, and nested Asset trees (Limble open-sourced `@limble/limble-tree`, an Angular visual tree component used in their UI).
- **Parts & Inventory:** Current part quantities, Parts Usage per task, Units of Measure (UOM), and automated reorder alerts.
- **Purchasing & Financials:** Purchase Orders, Vendors, Bills, General Ledgers (GL), and Budgets — notably richer financial primitives than many SMB CMMS peers.
- **Users, Roles & Teams:** Granular role-based access control, Teams, and multi-region/multi-site partitioning.
- **Metadata & Events:** Priorities, Tags, Statuses, and HTTPS POST JSON Webhooks.
- **Compliance:** Dedicated **21 CFR Part 11** environment (`21cfr-api.limblecmms.com`) for FDA-regulated life sciences / pharma organizations.

## 2. Standout Differentiators for Nuvolo Bot to Study

1. **Unified Task Architecture:** Treating WOs, PMs, and Work Requests as typed Tasks simplifies API queries, reporting, and mobile UI.
2. **Built-in Financial Entities (GLs, Budgets, Bills, POs):** Native API exposure for General Ledgers and Budgets enables tight ERP cost-center alignment.
3. **Regional + 21 CFR Part 11 Isolation:** Dedicated API endpoints per data residency region (US, CA, AU, EU) plus a dedicated 21 CFR Part 11 compliant stack.
4. **Open-Source UI Tree (`@limble/limble-tree`):** Clean visual hierarchy rendering for deep parent-child asset/location trees.

## Verified Sources

- https://documenter.getpostman.com/view/5190375/SVfRsT5S
- https://apis.io/providers/limble-cmms/
- https://apis.io/asyncapis/limble-cmms/limble-cmms-webhooks/
- https://limble.com/learn/implementation
