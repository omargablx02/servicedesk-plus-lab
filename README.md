# ManageEngine ServiceDesk Plus - Ticket Case Studies

This repository documents a ManageEngine ServiceDesk Plus Cloud lab built for a fictional Omani company, **Omar IT Lab**. It was created to practice IT support / service desk work in a realistic ticketing environment (not production). The lab was built during a 30-day ManageEngine trial that started on **16 December 2026**, and it includes **13 simulated tickets** (IDs 36-48), all closed.

## What this demonstrates

- Handling a mix of incidents and service requests across High/Medium/Normal/Low priorities (ERP, network, hardware, CCTV, access, Microsoft 365, and printers).
- Recording symptoms, checks, root cause, fix, and closure for each ticket.
- Troubleshooting across network/switching/Wi-Fi/PoE, endpoint hardware, ERP/application access, and identity/onboarding tasks.

## What was configured

The lab setup (sites, departments, categories, SLA matrix, and closure codes) is documented here:
- [docs/configuration.md](docs/configuration.md)

## Tickets

Overview screenshot: [My Completed Requests (1-13 of 13)](evidence/14-my-requests-overview.png)

| ID | Subject | Category | Priority | Status | Case study |
|---:|---------|----------|----------|--------|------------|
| 36 | Odoo ERP not accessible for Finance team | ERP | High | Closed | [T36](docs/tickets/t36-odoo-erp-unavailable.md) |
| 37 | Warehouse network down | Network | High | Closed | [T37](docs/tickets/t37-warehouse-network-down.md) |
| 38 | Two warehouse cameras offline (CAM-07/CAM-08) | CCTV | High | Closed | [T38](docs/tickets/t38-two-warehouse-cameras-offline.md) |
| 39 | Laptop stuck in restart loop after Windows update | Hardware | Medium | Closed | [T39](docs/tickets/t39-laptop-restart-loop.md) |
| 40 | Wi-Fi dropping in Meeting Room 2 | Network | Medium | Closed | [T40](docs/tickets/t40-wifi-dropping-meeting-room.md) |
| 41 | Shared folder access for Finance | Access | Normal | Closed | [T41](docs/tickets/t41-shared-folder-access-finance.md) |
| 42 | New joiner account setup, Finance (AD/M365/mailbox/folder access) | Microsoft 365 / Access | Normal | Closed | [T42](docs/tickets/t42-new-joiner-finance.md) |
| 43 | Toner replacement for Sales printer | Printers | Low | Closed | [T43](docs/tickets/t43-toner-replacement-sales-printer.md) |
| 44 | How to export monthly sales report from Odoo | ERP | Low | Closed | [T44](docs/tickets/t44-export-odoo-sales-report.md) |
| 45 | Kitchen PC powers on but shows no display | Hardware | Medium | Closed | [T45](docs/tickets/t45-kitchen-pc-no-display.md) |
| 46 | Salesforce sign-in blocked, verification code rejected | Access | Medium | Closed | [T46](docs/tickets/t46-salesforce-sign-in-verification.md) |
| 47 | Fingerprint attendance device down, employees cannot clock in | Hardware / Network | High | Closed | [T47](docs/tickets/t47-fingerprint-attendance-device-down.md) |
| 48 | Finance department lost network and internet access | Network | High | Closed | [T48](docs/tickets/t48-finance-network-internet-access.md) |

## What I learned / what I would do next

- I learned how to structure a service desk queue with sites, departments, categories, priorities, and SLAs so tickets can be triaged consistently.
- I practiced writing ticket notes that capture symptom, checks, root cause, fix, and closure.
- Next: attach the correct Site/Group/Category on every ticket record in the tool and capture resolution timestamps if they are available.

## Evidence note

The tenant, users, company name, and tickets in this repository are fictional and were created for practice in a ManageEngine ServiceDesk Plus Cloud trial environment. No real employer data, real user data, credentials, or production systems are included.
