---

# 📄 Notification Settings – Talent Alerts

**Event: Deadline related reminders**

---

### 🎯 User Story

**As a Talent, I want to receive notifications before a listing’s submission deadline, so that I can manage my work and submit on time.**

---

### 📋 Business Logic (Actual Flow)

1. A Sponsor creates a listing (bounty / project / sponsorship) with a defined submission deadline.
2. A Talent is eligible to submit or has already submitted to the listing.
3. The system triggers a **deadline reminder** before the listing deadline (e.g., 72h prior).
4. The system checks the Talent’s notification settings for *Deadline related reminders*:

   * **Email = true** → system sends an email reminder.
   * **In-App = true** → system creates a notification in the Notification Center.

---

### ✅ Acceptance Criteria

**Scenario 1: Both channels enabled**

* **Given** Talent has Email ✓ and In-App ✓ for *Deadline related reminders*
* **When** the system triggers a reminder for a listing’s submission deadline
* **Then** the Talent receives an **email reminder**
* **And** the Talent sees an **in-app notification** in Notification Center.

---

**Scenario 2: Email only enabled**

* **Given** Talent has Email ✓ and In-App ✗
* **When** the system triggers a deadline reminder
* **Then** the Talent receives an **email reminder**
* **And** no in-app notification is created.

---

**Scenario 3: In-App only enabled**

* **Given** Talent has Email ✗ and In-App ✓
* **When** the system triggers a deadline reminder
* **Then** the Talent sees an **in-app notification**
* **And** no email notification is sent.

---

**Scenario 4: Both channels disabled**

* **Given** Talent has Email ✗ and In-App ✗
* **When** the system triggers a deadline reminder
* **Then** no notifications are delivered.

---
