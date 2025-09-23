---

# 📄 Notification Settings – Sponsor Alerts

## Event: *Notes received on submission*

### 🎯 User Story

**As a Sponsor, I want to receive notifications when someone leaves a note on a submission to my listing, so that I can quickly review additional clarifications, feedback, or important details tied to the submission.**

---

### 📋 Business Logic (Actual Flow)

1. A Talent submits work to a Sponsor’s listing (bounty / project / sponsorship).
2. Another user (e.g., admin, sponsor or creator) posts a **note** on that specific submission.
3. Sponsor has notification settings enabled for *Notes received on submission*:

   * **Email = true** → system sends an email notification.
   * **In-App = true** → system creates a notification in the Notification Center.
4. Sponsor receives:

   * Email in their inbox (if Email enabled).
   * New in-app notification (if In-App enabled).

---

### ✅ Acceptance Criteria

**Scenario 1: Both channels enabled**

* **Given** Sponsor has Email ✓ and In-App ✓ for *Notes received on submission*
* **When** a note is posted on a submission to their listing
* **Then** the Sponsor receives an email notification
* **And** the Sponsor sees a new notification in Notification Center.

**Scenario 2: Email only enabled**

* **Given** Sponsor has Email ✓ and In-App ✗
* **When** a note is posted on a submission to their listing
* **Then** the Sponsor receives an email notification
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** Sponsor has Email ✗ and In-App ✓
* **When** a note is posted on a submission to their listing
* **Then** the Sponsor sees a new in-app notification
* **And** no email notification is sent.

**Scenario 4: Both channels disabled**

* **Given** Sponsor has Email ✗ and In-App ✗
* **When** a note is posted on a submission to their listing
* **Then** no notifications are delivered.

---
