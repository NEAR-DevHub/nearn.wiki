---

📄 **Notification Settings – Talent Alerts**

**Event:** Scout Invitation Received

🎯 **User Story**
As a Talent, I want to receive a notification when a Sponsor scouts me from their Sponsor Dashboard, so that I can review the invitation and decide whether I want to engage with the opportunity.

📋 **Business Logic (Actual Flow)**
When a Sponsor sends a **Scout Invitation** from their Sponsor Dashboard:

1. The system creates a **Scout Invitation** linked to the Talent profile.
2. It checks the Talent’s notification settings for **Scout Invitations**.
3. If notifications are enabled, the system sends a notification through the selected channels.

**Supported Events:**

* `scoutInvitationReceived` → A Sponsor sends a scout invitation to a Talent from the Sponsor Dashboard.

**Recipients:**

* The Talent who was scouted.

**Channel Rules:**

* **Email = true** → System sends an email notification about the new scout invitation.
* **In-App = true** → System creates an in-app notification in the Notification Center.

---

✅ **Acceptance Criteria**

**Scenario 1: Both channels enabled**

* **Given** the Talent has Email ✓ and In-App ✓ for Scout Invitation Notifications
* **When** a Sponsor sends a scout invitation from their Sponsor Dashboard
* **Then** the Talent receives an email notification with the invitation details
* **And** sees a new notification in the Notification Center.

**Scenario 2: Email only enabled**

* **Given** the Talent has Email ✓ and In-App ✗ for Scout Invitation Notifications
* **When** a Sponsor sends a scout invitation
* **Then** the Talent receives an email notification
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** the Talent has Email ✗ and In-App ✓ for Scout Invitation Notifications
* **When** a Sponsor sends a scout invitation
* **Then** the Talent sees a new notification in the Notification Center
* **And** no email notification is sent.

**Scenario 4: Both channels disabled**

* **Given** the Talent has Email ✗ and In-App ✗ for Scout Invitation Notifications
* **When** a Sponsor sends a scout invitation
* **Then** no notification is delivered.

---

**Notes / Additional Rules:**
* If the invitation is withdrawn before the Talent interacts with it, the notification should either remain but show an “Invitation expired” state, or be removed (based on final product decision).

---
