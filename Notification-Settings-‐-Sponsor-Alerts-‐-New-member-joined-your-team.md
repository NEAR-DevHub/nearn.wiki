---

# 📄 Notification Settings – Sponsor Alerts

## Event: *New member joined your team*

### 🎯 User Story

**As a Sponsor (team owner or admin), I want to receive a notification when a new member joins my team, so that I can stay updated about changes in my team’s composition.**

---

### 📋 Business Logic (Actual Flow)

1. A Sponsor creates a **team** or already has an existing one.
2. A Talent (or another user, Sponsor) accepts an invite / request and successfully joins the Sponsor’s team.
3. The system checks Sponsor’s notification settings for *New member joined your team*:

   * **Email = true** → system sends an email notification.
   * **In-App = true** → system creates a notification in Notification Center.
4. Sponsor receives the notification in one or both channels (depending on their preferences).

---

### ✅ Acceptance Criteria

**Scenario 1: Both channels enabled**

* **Given** Sponsor has Email ✓ and In-App ✓ for *New member joined your team*
* **When** a new member joins their team
* **Then** the Sponsor receives an email notification
* **And** the Sponsor sees a new in-app notification in Notification Center.

**Scenario 2: Email only enabled**

* **Given** Sponsor has Email ✓ and In-App ✗
* **When** a new member joins their team
* **Then** the Sponsor receives an email notification
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** Sponsor has Email ✗ and In-App ✓
* **When** a new member joins their team
* **Then** the Sponsor sees a new in-app notification
* **And** no email notification is sent.

**Scenario 4: Both channels disabled**

* **Given** Sponsor has Email ✗ and In-App ✗
* **When** a new member joins their team
* **Then** no notifications are delivered.

---
