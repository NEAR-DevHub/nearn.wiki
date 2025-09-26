---

📄 **Notification Settings – Sponsor Alerts**

**Event:** NEAR Treasury Related Notifications

---

🎯 **User Story**
As a Sponsor, I want to be notified about the outcome of my NEAR Treasury proposal, so that I can quickly understand whether it was approved, paid, or rejected.

---

📋 **Business Logic (Actual Flow)**

A Sponsor submits a funding request to the NEAR Treasury. The system sends a notification based on the **proposal status**:

| Status       | Description                                                                   |
| ------------ | ----------------------------------------------------------------------------- |
| **Approved** | The proposal has been approved by the Treasury. Payment may still be pending. |
| **Paid**     | The approved proposal has been paid.                                          |
| **Rejected** | The proposal has been explicitly rejected.                                    |

**Notification delivery depends on the Sponsor’s settings for NEAR Treasury Related Notifications:**

* **Email = true** → System sends an email notification.
* **In-App = true** → System creates a notification in the Notification Center.

---

✅ **Acceptance Criteria**

**Scenario 1: Proposal Approved**

* **Given** Sponsor has Email ✓ and/or In-App ✓ for NEAR Treasury Related Notifications
* **When** their proposal status changes to **Approved**
* **Then** the Sponsor receives a notification (Email, In-App, or both depending on settings).

**Scenario 2: Proposal Paid**

* **Given** Sponsor has Email ✓ and/or In-App ✓ for NEAR Treasury Related Notifications
* **When** their proposal status changes to **Paid**
* **Then** the Sponsor receives a notification (Email, In-App, or both depending on settings).

**Scenario 3: Proposal Rejected**

* **Given** Sponsor has Email ✓ and/or In-App ✓ for NEAR Treasury Related Notifications
* **When** their proposal status changes to **Rejected**
* **Then** the Sponsor receives a notification (Email, In-App, or both depending on settings).

**Scenario 4: Both channels disabled**

* **Given** Sponsor has Email ✗ and In-App ✗ for NEAR Treasury Related Notifications
* **When** their proposal reaches any of the statuses above (Approved, Paid, Rejected)
* **Then** no notifications are delivered.

---