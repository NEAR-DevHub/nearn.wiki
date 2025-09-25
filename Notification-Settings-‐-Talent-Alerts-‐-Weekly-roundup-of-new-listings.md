---

📄 **Notification Settings – Talent Alerts**

**Event:** Weekly Roundup – New Listings

🎯 **User Story**
As a Talent, I want to receive a weekly email summary of new listings that match my skills, so that I can review all relevant opportunities at once without missing anything.

📋 **Business Logic (Actual Flow)**

1. At the scheduled time (every Thursday, 12:00 PM), the system collects all new listings created during the past week.
2. Filters the listings by Talent’s subscribed skills.
3. Checks Talent’s notification settings for **Weekly Roundup Alerts**.
4. Sends a single email summarizing all new listings to each eligible Talent.

**Supported Events:**

* New Listings Created (newListing) → All bounties, projects, or sponsorships added in the last 7 days.

**Recipients:**

* All Talent subscribed to at least one skill that matches a new listing in the last week.

**Channel Rules:**

* **Email = true** → system sends a single weekly email with a summary of new listings.
* **In-App** → Not supported yet.

✅ **Acceptance Criteria**

**Scenario 1: Email enabled**

* **Given** Talent has Email ✓ for Weekly Roundup Alerts
* **When** the weekly cronjob runs on Thursday 12:00 PM
* **Then** the Talent receives a single email listing all new listings created in the past week that match their skills.

**Scenario 2: Email disabled**

* **Given** Talent has Email ✗ for Weekly Roundup Alerts
* **When** the weekly cronjob runs
* **Then** no email is delivered.

**Notes / Additional Rules:**

* Only active subscriptions trigger the weekly roundup. Talent not subscribed to any relevant skills receives nothing.
* The email should include: listing title, type (bounty/project/sponsorship), reward, deadline, and a link to the listing.
* Duplicate listings should be avoided; if a listing matches multiple skills, it appears only once in the email.

---