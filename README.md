# ServiceNow Equipment Request – v1.0 (Foundation)

## Overview
This project is a **ServiceNow Equipment Request system (v1.0)** built as a scoped application on a Personal Developer Instance (PDI).

It focuses on **structured equipment requests through Service Catalog**, pricing calculation, and role-based access control.
This version represents the **foundation layer** of a larger equipment lifecycle solution.

---

## Problem Statement
Many organizations handle IT equipment requests through emails or unstructured tickets, resulting in:
- Missing approvals
- Incorrect pricing
- Poor visibility into request status

This project demonstrates how ServiceNow can standardize and automate the request intake process.

---

## Features
- Service Catalog-based Equipment Request
- Equipment category selection using CMDB reference data
- Dynamic total cost calculation using client-side scripting
- Read-only calculated fields for data integrity
- Custom request table for fulfillment tracking
- Role-based access control (ACLs + roles)

---

## Technical Highlights
- **Platform:** ServiceNow (Personal Developer Instance)
- **Application Type:** Scoped application
- **UI:** Service Catalog
- **Client Logic:** Catalog Client Scripts
- **Data Modeling:** Custom tables and dictionary entries
- **Security:** ACLs, custom roles, and role mappings
- **Reference Qualifiers:** Controlled equipment category selection from CMDB

---

## Repository Structure
- update-sets/ -> Exported ServiceNow Update Set
- screenshots/ -> Catalog form, scripts, and request examples

---

## Limitations (v1.0)
- No inventory or stock management
- No asset assignment or return lifecycle
- No SLA tracking
- No automated procurement flow

---

## Planned Improvements (v2.0)
- Inventory and asset lifecycle management
- Automated stock reservation
- Fulfillment and return workflows
- SLA definitions and reporting dashboards
- Optional AI-assisted request triage

---

## Author
**Toqa Elsayed**  
Junior ServiceNow Developer
