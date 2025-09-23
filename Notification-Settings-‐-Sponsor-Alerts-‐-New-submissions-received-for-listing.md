---

# 📄 Notification Settings – Sponsor Alerts

## Event: *New submissions received for listing*

### 🎯 User Story

**As a Sponsor, I want to receive notifications when a Talent submits work to my listing, so that I am immediately aware of new submissions and can review them without delays.**

---

### 📋 Business Logic (Actual Flow)

1. Sponsor creates a listing (bounty, project, or sponsorship).
2. A Talent sends a submission to that listing.
3. Sponsor has notification settings enabled for *New submissions received for listing*:

   * **Email = true** → system sends an email notification.
   * **In-App = true** → system creates a notification in the Notification Center.
4. Sponsor receives:

   * Email in their inbox (if Email enabled).
   * New in-app notification (if In-App enabled).

---

### ✅ Acceptance Criteria

**Scenario 1: Both channels enabled**

* **Given** Sponsor has Email ✓ and In-App ✓ for *New submissions received for listing*
* **When** a Talent submits to the Sponsor’s listing
* **Then** the Sponsor receives an email notification
* **And** the Sponsor sees a new notification in Notification Center.

**Scenario 2: Email only enabled**

* **Given** Sponsor has Email ✓ and In-App ✗
* **When** a Talent submits to the Sponsor’s listing
* **Then** the Sponsor receives an email notification
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** Sponsor has Email ✗ and In-App ✓
* **When** a Talent submits to the Sponsor’s listing
* **Then** the Sponsor sees a new in-app notification
* **And** no email notification is sent.

**Scenario 4: Both channels disabled**

* **Given** Sponsor has Email ✗ and In-App ✗
* **When** a Talent submits to the Sponsor’s listing
* **Then** no notifications are delivered.

---
