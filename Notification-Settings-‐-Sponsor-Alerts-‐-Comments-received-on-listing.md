# 📄 Notification Settings – Sponsor Alerts

## Event: *Comments received on listing*

### 🎯 User Story

**As a Sponsor, I want to receive notifications when someone leaves a comment on my listing, so that I can stay informed about questions, clarifications, or discussions related to my active work opportunities.**

---

### 📋 Business Logic (Actual Flow)

1. A Sponsor creates a listing (bounty / project / sponsorship).
2. A Talent or another user posts a **comment** under that listing.
3. Sponsor has notification settings enabled for *Comments received on listing*:

   * **Email = true** → system sends an email notification.
   * **In-App = true** → system creates a notification in the Notification Center.
4. Sponsor receives:

   * Email in their inbox (if Email enabled).
   * New in-app notification (if In-App enabled).

---

### ✅ Acceptance Criteria

**Scenario 1: Both channels enabled**

* **Given** Sponsor has Email ✓ and In-App ✓ for *Comments received on listing*
* **When** a comment is posted on their listing
* **Then** the Sponsor receives an email notification
* **And** the Sponsor sees a new notification in Notification Center.

**Scenario 2: Email only enabled**

* **Given** Sponsor has Email ✓ and In-App ✗
* **When** a comment is posted on their listing
* **Then** the Sponsor receives an email notification
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** Sponsor has Email ✗ and In-App ✓
* **When** a comment is posted on their listing
* **Then** the Sponsor sees a new in-app notification
* **And** no email notification is sent.

**Scenario 4: Both channels disabled**

* **Given** Sponsor has Email ✗ and In-App ✗
* **When** a comment is posted on their listing
* **Then** no notifications are delivered.

---
