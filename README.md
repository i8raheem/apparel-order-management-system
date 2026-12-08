# Apparel Order Management System

A cloud order management system (OMS) for a retail and wholesale apparel business. Started part-time in mid-2026
and taken live over about four months of part-time work.

> Showcase repository: screenshots and a description only. Screens were captured from the system running
> locally on sample data; no real customer, staff or business data is shown. The client's name and logo are hidden.

## The problem

The business needed one system for its whole order path: orders from WhatsApp and the in-store tablet, design
files, production stages and payments, shared by admin, designers and production staff.

## What the system does

- Tablet order intake in the store, and order entry by customer service.
- Design file management for every order.
- Production-stage tracking from order to delivery, with a weekly plan.
- Role-based permissions (admin, designers, production).
- Payment rules built in: an order does not go to embroidery before it is paid.

## My role

Requirements gathering, process mapping, specification, acceptance testing, deployment, and staff training.

## In use

| | |
|---|---|
| Users | 7 staff (admin, designers, production) |
| Orders | about 140 a month |
| Trained | 4 users so far |
| Releases | test-gated: every change ships only after the full automated test suite passes, with a backup and rollback ready |

**Tools:** Node.js, Prisma, PostgreSQL, Docker Compose, automated testing, backup and rollback.

## How an order moves

```mermaid
flowchart LR
  A[New order<br/>WhatsApp or store tablet] --> B[Order entered in the OMS]
  B --> C[Design prepared<br/>files uploaded]
  C --> D{Customer approves?}
  D -- No, revise --> C
  D -- Yes --> E[Balance paid]
  E --> F[Embroidery]
  F --> G[Sewing and finishing]
  G --> H{Delivery}
  H --> I[Pickup in store]
  H --> J[Shipping]
```

## Screenshots

**Order list with production stage, due date and payment (sample orders)**

![Order list with production stage, due date and payment (sample orders)](docs/screenshots/01-orders.png)

**Weekly plan: the work sequence for embroidery, tailoring and shipping**

![Weekly plan: the work sequence for embroidery, tailoring and shipping](docs/screenshots/02-weekly-plan.png)

**Reports: sales, collected, outstanding, time per stage**

![Reports: sales, collected, outstanding, time per stage](docs/screenshots/03-reports.png)

Related: [Design preview studio](https://github.com/i8raheem/design-preview-studio) · [Order process (BPMN)](https://github.com/i8raheem/order-process-bpmn)

## How it was built

Built AI-assisted with Claude Code: I gathered the requirements, wrote the specification, and reviewed and tested every release.

---

Source code is private and available on request.
[LinkedIn](https://www.linkedin.com/in/ibgoush/)

All rights reserved. No licence is granted to use, copy or modify any part of this repository.
