---

# 📄 Notification Settings – Sponsor Alerts

## Event: *NEAR Treasury Related Notifications*

### 🎯 User Story

**As a Sponsor, I want to be notified about the outcome of my NEAR Treasury proposal, so that I can quickly understand whether it was approved, rejected, or expired.**

---

### 📋 Business Logic (Actual Flow)

A Sponsor submits a funding request to the **NEAR Treasury**.
The system sends a notification in one of three cases:

1. **Approved & Paid** → The proposal was approved and the payment executed.
2. **Rejected** → The proposal was explicitly rejected.
3. **Expired** → The proposal was ignored and expired automatically after **7 days**.

Notification delivery depends on Sponsor’s settings for *NEAR Treasury Related Notifications*:

* **Email = true** → system sends an email notification.
* **In-App = true** → system creates a notification in the Notification Center.

---

### ✅ Acceptance Criteria

**Scenario 1: Proposal Approved & Paid**

* **Given** Sponsor has Email ✓ and/or In-App ✓ for *NEAR Treasury Related Notifications*
* **When** their proposal is approved and payment is executed
* **Then** the Sponsor receives a notification (Email, In-App, or both depending on settings).

**Scenario 2: Proposal Rejected**

* **Given** Sponsor has Email ✓ and/or In-App ✓ for *NEAR Treasury Related Notifications*
* **When** their proposal is rejected
* **Then** the Sponsor receives a notification (Email, In-App, or both depending on settings).

**Scenario 3: Proposal Expired**

* **Given** Sponsor has Email ✓ and/or In-App ✓ for *NEAR Treasury Related Notifications*
* **When** their proposal is ignored and expires after 7 days
* **Then** the Sponsor receives a notification (Email, In-App, or both depending on settings).

**Scenario 4: Both channels disabled**

* **Given** Sponsor has Email ✗ and In-App ✗ for *NEAR Treasury Related Notifications*
* **When** their proposal reaches any of the above outcomes (Approved & Paid, Rejected, Expired)
* **Then** no notifications are delivered.

---
