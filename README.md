# CafeGrowth | Full-Stack Engineering Portfolio

**A customer engagement and retention platform for cafés and restaurants.**

[View the live Urban Brew Café demo](https://cafegrowth-demo-urbanbrew.onrender.com/)

> The hosted demo runs on a free cloud instance and may take a minute to wake up. It uses fictional demo customers, not real customer records.

## Product showcase

![Urban Brew Café customer website featuring the digital menu and rewards](cafegrowth-demo.jpg)

## Project overview

CafeGrowth combines a customer-facing digital menu and QR-based rewards experience with an owner dashboard. The goal is to help small hospitality businesses manage customer engagement and measure promotional activity through a single web application.

This public repository documents the engineering work and demonstration features. The full commercial application remains in a separate private repository.

## Features

| Customer experience | Owner experience |
| --- | --- |
| Responsive café website and digital menu | Business overview and customer reporting |
| Table-specific QR entry points | QR code and menu management |
| Coupon signup and redemption | Coupon verification and duplicate redemption prevention |
| Promotional consent preferences | Campaign planning and simulated execution history |

## Campaign management and automation

- Configure marketing campaigns and filter eligible customers using promotional consent preferences.
- Schedule simulated birthday greetings, festival promotions and coupon-expiry reminders.
- Record simulated executions and recipient history, with safeguards against duplicate execution for the same event.
- The scheduler and campaign workflows are demonstrated with fictional customer data; actual WhatsApp and SMS delivery is not integrated.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, Vite, Tailwind CSS, React Router |
| Backend | Node.js, Express.js, REST APIs |
| Database | PostgreSQL, Neon |
| Deployment | Render, HTTPS, GitHub |
| Development | Git, Postman, automated backend tests |

## Architecture

```mermaid
flowchart TD
    A[Customer browser / QR entry] --> B[React web interface]
    O[Cafe owner] --> C[Protected owner dashboard]
    B --> D[Node.js / Express REST API]
    C --> D
    D --> E[(PostgreSQL / Neon)]
    D --> F[Campaign simulation]
    subgraph Render[Render hosted web application]
      B
      C
      D
      F
    end
```

The frontend and backend are served through a single HTTPS application. The API validates requests and persists menu, coupon, and customer data in a relational database. Owner workflows are protected by authentication and authorization controls.

## Engineering decisions

- **Relational data:** PostgreSQL models businesses, menu items, customers, coupons and campaigns.
- **Data integrity:** Coupon claims and redemptions include validation and safeguards against repeated use.
- **Access control:** Owner sessions and business-level authorization protect management operations.
- **Public demo isolation:** Fictional customer fixtures and a dedicated demo database separate the hosted showcase from real business data.
- **Testing:** The demo-hardening development checkpoint passed 29 automated server tests. The demonstration was verified using browser and API flows, including mobile access.
- **Deployment:** The application is hosted on Render with a cloud PostgreSQL database on Neon.

## Selected code samples

[View safe frontend source excerpts and an AI skill example](CODE-SAMPLES.md).

## AI skill development

A separate custom AI skill was designed for CafeGrowth marketing analytics. It interprets aggregate coupon data, calculates defensible retention-related metrics, checks data quality, and drafts measurable promotional recommendations for owner review. The skill is a read-only analysis workflow; it is not an autonomous messaging service or a live LLM integration inside the web application.

## Demonstration scope

- The public site is a synthetic sales demo.
- Automated campaign logic is demonstrated in simulation; live WhatsApp and SMS delivery are not integrated.
- Production deployment for real cafés would require further operational and security review.

## Author

Aman Sharma — B.Tech, Information Technology, Jabalpur Engineering College.

[LinkedIn](http://www.linkedin.com/in/aman-sharma-a1671225b) · [GitHub profile](https://github.com/Amansharma228)
