---

# 📄 Notification Settings – Sponsor Alerts

## Event: *Deadline related reminders*

### 🎯 User Story

**As a Sponsor, I want to receive reminders when a listing deadline has passed, so that I review submissions on time and select winners promptly.**

---

### 📋 Business Logic (Actual Flow)

There are **two types** of deadline reminders for Sponsors:

1. **Deadline Reached → “Go review submissions”**

   * Triggered when the listing deadline occurs.
   * Purpose: remind Sponsor to review new submissions.
   * *(This type does not exist yet; dev will add it.)*

2. **One Week After Deadline → “Please select winners ASAP”**

   * Triggered 7 days after the deadline if winners are still not selected.
   * Purpose: remind Sponsor to close the listing by selecting winners.
   * *(This type already exists and is live.)*

**Notification Channels:**

* **Email = true** → system sends an email reminder.
* **In-App = true** → system creates a reminder in Notification Center.
* Both channels work independently.

---

### ✅ Acceptance Criteria

**Scenario 1: Deadline reached**

* **Given** a Sponsor’s listing deadline is reached
* **And** Sponsor has Email ✓ and/or In-App ✓ for *Deadline related reminders*
* **When** the deadline passes
* **Then** the system sends:

  * An email reminder (if Email enabled)
  * An in-app reminder (if In-App enabled)
* **And** if both channels are disabled → no reminder is sent.

**Scenario 2: One week after deadline**

* **Given** a Sponsor’s listing deadline passed 7 days ago
* **And** winners are not selected yet
* **And** Sponsor has Email ✓ and/or In-App ✓ for *Deadline related reminders*
* **When** the 7-day mark is reached
* **Then** the system sends:

  * An email reminder (if Email enabled)
  * An in-app reminder (if In-App enabled)
* **And** if both channels are disabled → no reminder is sent.

---
