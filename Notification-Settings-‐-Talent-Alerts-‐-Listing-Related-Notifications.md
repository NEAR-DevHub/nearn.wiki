
---

📄 **Notification Settings – Talent Alerts**

**Event:** Listing Related Notifications

🎯 **User Story**
As a Talent, I want to receive notifications when a Sponsor updates a listing (bounty/project/sponsorship) I’m involved in, so that I can stay informed about changes that may affect my submissions.

📋 **Business Logic (Actual Flow)**
When a Sponsor makes changes to a listing, the system checks Talent’s notification settings for *Listing Related Notifications*.

Supported events:

* **Deadline Extended** (`deadlineExtended`) → Sponsor changes listing deadline.
* **Listing Edited (general changes)** → Sponsor updates key details of the listing (title, description, rewards, etc.).


Recipients:

* All **watchers/subscribers** of the listing.
* All **submitters** who submitted work to the listing.

Channel rules:

* **Email = true** → system sends an email notification about the listing update.
* **In-App = true** → system creates an in-app notification in Notification Center about the update.

✅ **Acceptance Criteria**

**Scenario 1: Both channels enabled**

* Given Talent has Email ✓ and In-App ✓ for Listing Related Notifications
* When a Sponsor updates the listing deadline
* Then the Talent receives an email notification about the deadline change
* And the Talent sees an in-app notification about the deadline change.

**Scenario 2: Email only enabled**

* Given Talent has Email ✓ and In-App ✗
* When a Sponsor updates the listing description
* Then the Talent receives an email notification about the listing change
* And no in-app notification is created.

**Scenario 3: In-App only enabled**

* Given Talent has Email ✗ and In-App ✓
* When a Sponsor announces winners for the listing
* Then the Talent sees an in-app notification about winners
* And no email notification is sent.

**Scenario 4: Both channels disabled**

* Given Talent has Email ✗ and In-App ✗
* When a Sponsor updates the listing (deadline, description, or winners)
* Then no notifications are delivered.

---
