# 📄 Notification Settings – Sponsor Alerts

## Event: *Submission edited*

### 🎯 User Story

**As a Sponsor, I want to receive notifications when a Talent edits an already submitted submission, so that I am aware of changes or updates made to the work and can review the latest version.**

---

### 📋 Business Logic (Actual Flow)

1. A Talent has already sent a submission to a Sponsor’s listing (bounty/project/sponsorship).
2. The same Talent edits their submission (updates text, attachments, or other submission details).
3. Sponsor has notification settings enabled for *Submission edited*:

   * **Email = true** → system sends an email notification.
   * **In-App = true** → system creates a notification in the Notification Center.
4. Sponsor receives:

   * Email in their inbox (if Email enabled).
   * New in-app notification (if In-App enabled).

---

### ✅ Acceptance Criteria

**Scenario 1: Both channels enabled**

* **Given** Sponsor has Email ✓ and In-App ✓ for *Submission edited*
* **When** a Talent edits an existing submission
* **Then** the Sponsor receives an email notification
* **And** the Sponsor sees a new notification in Notification Center.

**Scenario 2: Email only enabled**

* **Given** Sponsor has Email ✓ and In-App ✗
* **When** a Talent edits an existing submission
* **Then** the Sponsor receives an email notification
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** Sponsor has Email ✗ and In-App ✓
* **When** a Talent edits an existing submission
* **Then** the Sponsor sees a new in-app notification
* **And** no email notification is sent.

**Scenario 4: Both channels disabled**

* **Given** Sponsor has Email ✗ and In-App ✗
* **When** a Talent edits an existing submission
* **Then** no notifications are delivered.

---
