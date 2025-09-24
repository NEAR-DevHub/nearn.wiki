---

# 📄 Notification Settings – Talent Alerts

## Event: *New comments on my submission*

### 🎯 User Story

**As a Talent, I want to receive notifications when a Sponsor or another user comments on my submission, so that I can stay updated on feedback, questions, or discussions related to my work.**

---

### 📋 Business Logic (Actual Flow)

1. Talent submits work to a listing (bounty / project / sponsorship).
2. A Sponsor or another user posts a **comment** under that submission.
3. The system checks the Talent’s notification settings for *New comments on my submission*:

   * **Email = true** → system sends an email notification.
   * **In-App = true** → system creates a notification in the Notification Center.
4. Talent receives the notification in one or both channels depending on preferences.

---

### ✅ Acceptance Criteria

**Scenario 1: Both channels enabled**

* **Given** Talent has Email ✓ and In-App ✓ for *New comments on my submission*
* **When** a new comment is added to their submission
* **Then** the Talent receives an email notification
* **And** the Talent sees a new in-app notification in Notification Center.

**Scenario 2: Email only enabled**

* **Given** Talent has Email ✓ and In-App ✗
* **When** a new comment is added to their submission
* **Then** the Talent receives an email notification
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** Talent has Email ✗ and In-App ✓
* **When** a new comment is added to their submission
* **Then** the Talent sees a new in-app notification
* **And** no email notification is sent.

**Scenario 4: Both channels disabled**

* **Given** Talent has Email ✗ and In-App ✗
* **When** a new comment is added to their submission
* **Then** no notifications are delivered.

---
