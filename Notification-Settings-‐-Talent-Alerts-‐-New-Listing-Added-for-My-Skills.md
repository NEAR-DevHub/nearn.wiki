---

📄 **Notification Settings – Talent Alerts**

**Event:** New Listing Added for My Skills

🎯 **User Story**
As a Talent, I want to receive email notifications when a Sponsor creates a new listing that matches my skills, so that I can quickly discover opportunities relevant to me.

📋 **Business Logic (Actual Flow)**
When a Sponsor creates a new listing, the system:

1. Checks the listing’s required skills.
2. Matches them against Talent’s subscribed skills.
3. Verifies the Talent’s notification settings for **New Listing Alerts**.

**Supported Events:**

* New Listing Created (newListing) → A Sponsor adds a new bounty, project, or sponsorship.

**Recipients:**

* All Talent subscribed to the matching skill(s).

**Channel Rules:**

* **Email = true** → system sends an email notification about the new listing.
* **In-App** → Not supported yet.

✅ **Acceptance Criteria**

**Scenario 1: Email enabled**

* **Given** Talent has Email ✓ for New Listing Alerts
* **When** a Sponsor adds a new listing matching Talent’s skills
* **Then** the Talent receives an email notification about the new listing.

**Scenario 2: Email disabled**

* **Given** Talent has Email ✗ for New Listing Alerts
* **When** a Sponsor adds a new listing matching Talent’s skills
* **Then** no notification is delivered.

**Notes / Additional Rules:**

* Only active subscriptions trigger notifications; Talent not subscribed to the relevant skill receives nothing.
* Email notifications should include a link to the new listing and relevant metadata (type, reward, deadline).
* The system should handle multiple new listings efficiently without sending duplicate emails.

---
