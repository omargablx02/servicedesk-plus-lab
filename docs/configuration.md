# Lab configuration (intended)

This document describes the intended setup for the **Omar IT Lab** ManageEngine ServiceDesk Plus Cloud lab (fictional company, built for practice). It reflects the configuration plan for the lab; it does **not** claim that every ticket record already has Site, Group, or Category attached.

## Environment

- Product: ManageEngine ServiceDesk Plus Cloud (Zoho Corp is the parent company, not the product name).
- Tenant/company (fictional): Omar IT Lab.
- Trial: 30-day trial started 16 December 2026.
- Scope: simulation/lab only (no production systems, no real users).

## Sites

| Site |
|------|
| Head Office |
| Branch |

## Departments

| Department |
|------------|
| IT |
| Sales |
| Warehouse |
| Finance |

## Technician and requester model

- Technician: 1 (lab owner account).
- Requesters: 5 fictional requester accounts using `@omaritlab.local` addresses (fictional users).
- Requester names shown in screenshots are fictional lab identities.

## Category tree (intended)

| Category | Example use |
|----------|-------------|
| ERP | Odoo access/availability and how-to requests |
| Network | LAN/Wi-Fi/connectivity issues |
| Hardware | Endpoints, peripherals, attendance device |
| CCTV | Camera/NVR issues |
| Microsoft 365 | Mailbox/account setup requests |
| Access | Shared folder/permission/sign-in access requests |
| Printers | Printer/toner issues |

## Priority / SLA matrix (intended)

| Priority | Response time | Resolution time |
|----------|---------------|-----------------|
| High | 30 min | 4 h |
| Medium | 1 h | 8 h |
| Normal | 4 h | 1 day |
| Low | 8 h | 2 days |

## Closure code

Tickets in this lab were closed with closure code **Success** (recorded in the ticket case studies in this repo).

## Ticket record fields (status)

The exported/screenshotted ticket list confirms: ID, subject, requester (fictional), technician, status (Closed), and due-by date.  
Not claimed as completed for every ticket: Site, Group, and Category field attachment inside the tool. Resolution timestamps are not recorded in this repo.
