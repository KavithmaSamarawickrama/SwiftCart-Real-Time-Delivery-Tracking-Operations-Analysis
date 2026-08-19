# SwiftCart — Real-Time Delivery Tracking & Operations Analysis

## 📌 Project Overview

SwiftCart is a fictional last-mile delivery company experiencing a high volume of customer support calls related to order status. Customers frequently contact support asking, "Where is my order?", while dispatchers manually update delivery statuses using a shared spreadsheet.

This Business Analyst case study focuses on designing a **real-time delivery tracking and operations solution** that provides visibility across the complete delivery lifecycle:

**Order → Dispatch → In Transit → Delivery → Confirmation**

The project demonstrates how business requirements can be translated into actionable Agile requirements, process models, SQL analysis, and User Acceptance Testing (UAT).

> **Note:** SwiftCart is a fictional business created for portfolio purposes. Stakeholders, operational figures, and business scenarios are simulated.

---

## 🎯 Business Problem

The current delivery process has several operational challenges:

- Customers have limited visibility into their orders.
- Approximately **200 customer support calls per day** are related to order tracking.
- Dispatchers manually update delivery statuses using a shared spreadsheet.
- Customers cannot easily determine the current location of their delivery.
- Failed delivery attempts require manual follow-up.
- Driver location tracking creates a legitimate privacy concern if tracking continues outside active deliveries.

### Business Goal

Design a digital delivery tracking solution that enables:

- Real-time order visibility for customers.
- Better operational visibility for dispatchers.
- Accurate delivery status updates.
- Delivery confirmation and Proof of Delivery.
- Clear handling of failed delivery attempts.
- Driver location privacy outside active delivery windows.

---

## 👥 Stakeholders

| Stakeholder | Primary Responsibility | Key Concern |
|---|---|---|
| Head of Dispatch Operations | Delivery operations | Visibility of active deliveries and exceptions |
| Customer Support Lead | Customer support | Reducing "Where is my order?" calls |
| Driver/Rider Representative | Driver operations | Privacy and continuous location tracking |
| Product Owner | Product direction | Customer experience and business value |
| Customer | Delivery recipient | Accurate order status and ETA |

---

## 🔍 Business Analysis Approach

The project follows a structured Business Analysis lifecycle:

1. Stakeholder identification
2. Business problem analysis
3. Requirement elicitation
4. Stakeholder conflict analysis
5. User story development
6. Acceptance criteria definition
7. Use case modelling
8. Process / sequence flow modelling
9. SQL-based operational analysis
10. UAT test design
11. Case study and solution recommendation

---

## 🧩 Key Business Requirements

The proposed solution should allow customers to:

- View their current order status.
- Track an active delivery in real time.
- View the driver's last known location when GPS updates stop.
- View an estimated arrival time.
- Receive delivery confirmation.

The solution should allow dispatchers to:

- View active deliveries.
- Update delivery statuses.
- Identify delayed deliveries.
- Monitor failed delivery attempts.
- Support operational follow-up.

The solution should allow drivers to:

- Start an active delivery.
- Share location during an active delivery.
- Confirm successful delivery.
- Submit Proof of Delivery.
- Record failed delivery attempts.
- Enter an explicit **Off-Duty** state.

---

## 🔐 Key Stakeholder Conflict & BA Decision

One of the key challenges identified during stakeholder analysis was the conflict between:

**Customer requirement:**

> Customers want full real-time visibility of their delivery.

**Driver concern:**

> Continuous location tracking could result in drivers being tracked outside active deliveries.

Instead of treating either requirement as absolute, the requirement was reframed around the actual business need.

### Agreed Business Rule

**Driver location is visible to customers only during an active delivery window.**

When the delivery ends or the driver enters **Off-Duty** status:

**Live location sharing stops.**

This provides:

- Real-time visibility when customers actually need it.
- A clear privacy boundary for drivers.
- A measurable and testable business rule.
- A requirement that can be consistently reflected across Jira, use cases, process flows, and UAT.

This demonstrates a key BA capability: **resolving conflicting stakeholder requirements through requirement clarification and scope definition.**

---

# 📋 Requirements & Agile Backlog

The requirements were structured into three major Jira Epics.

### Epic 1 — Real-Time Order Tracking

Example capabilities:

- Customer views current order status.
- Customer tracks active delivery on a map.
- Customer sees estimated arrival time.
- Last-known location is displayed when GPS updates stop.
- Location visibility is restricted outside active delivery windows.

### Epic 2 — Dispatcher Status Updates

Example capabilities:

- Dispatcher updates order status.
- Dispatcher views active deliveries.
- Dispatcher identifies delayed orders.
- Dispatcher monitors failed delivery attempts.

### Epic 3 — Delivery Confirmation & Proof of Delivery

Example capabilities:

- Driver confirms successful delivery.
- Driver submits Proof of Delivery.
- System records delivery timestamp.
- Driver records failed delivery attempts.
- Dispatcher receives failed-delivery information for follow-up.

---

# 📝 User Stories & Acceptance Criteria

User stories were written using the standard Agile format:

> **As a [role], I want [capability], so that [business benefit].**

Acceptance criteria were defined using **Given–When–Then** format.

### Example

**User Story**

> As a customer, I want to see my order's live status and driver location, so that I do not need to contact support to ask where my order is.

**Acceptance Criteria**

```text
Given an order has been dispatched
When the customer opens the tracking page
Then the customer can see the current delivery status and driver location.
