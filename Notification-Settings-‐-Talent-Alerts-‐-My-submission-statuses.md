---

# 📄 Notification Settings – Talent Alerts

## Event: *My submission statuses*

### 🎯 User Story

**As a Talent, I want to receive notifications when the status of my submission changes, so that I can stay informed about the progress, decisions, and next steps related to my submitted work.**

---

### 📋 Business Logic (Actual Flow)

1. A Talent submits work to a listing (bounty / project / sponsorship).
2. The Sponsor or system updates the **status** of the submission [Submission Statuses](https://github.com/NEAR-DevHub/nearn/wiki/Submission-Statuses).
Only for Announce Winner events:
* Approved
* Rejected
* Paid
3. The system checks Talent’s notification settings for *My submission statuses*:

   * **Email = true** → system sends an email notification describing the status.
   * **In-App = true** → system creates a notification in the Notification Center with the updated status.

---

### ✅ Acceptance Criteria

**Scenario 1: Both channels enabled**

* **Given** Talent has Email ✓ and In-App ✓ for *My submission statuses*
* **When** the submission status changes (e.g., from *New* → *Reviewed*)
* **Then** the Talent receives an email notification with the new status
* **And** the Talent sees an in-app notification with the new status.

**Scenario 2: Email only enabled**

* **Given** Talent has Email ✓ and In-App ✗
* **When** the submission status changes
* **Then** the Talent receives an email notification with the new status
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** Talent has Email ✗ and In-App ✓
* **When** the submission status changes
* **Then** the Talent sees an in-app notification with the new status
* **And** no email notification is sent.

**Scenario 4: Both channels disabled**

* **Given** Talent has Email ✗ and In-App ✗
* **When** the submission status changes
* **Then** no notifications are delivered.

---
