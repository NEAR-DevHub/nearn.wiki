---

📄 **Notification Settings – General Alerts**

**Event:** Product Updates & Newsletters

---

🎯 **User Story**
As a user, I want to receive emails about product updates and newsletters, so that I can stay informed about new features, announcements, and relevant news from the platform.

---

📋 **Business Logic (Actual Flow)**

When the system sends a product update or newsletter:

1. It identifies all users who have **Email notifications enabled for General Alerts**.
2. Sends the email notification with the update or newsletter content.
3. No in-app notifications are created for these updates.

---

**Supported Events / Codes:**

| Event          | Code            | Trigger                                              | Recipient                                       |
| -------------- | --------------- | ---------------------------------------------------- | ----------------------------------------------- |
| Product Update | `productUpdate` | Platform releases a new feature or important change. | All users with Email enabled for General Alerts |
| Newsletter     | `newsletter`    | Scheduled or one-time newsletter sent by platform.   | All users with Email enabled for General Alerts |

---

📨 **Recipients:**

* Users who have Email enabled for General Alerts.

---

📬 **Channel Rules:**

* **Email only** → Sends email notification with content of update/newsletter.
* **In-App = false** → No in-app notification is created.

---

✅ **Acceptance Criteria**

**Scenario 1: Email enabled**

* **Given** the user has Email ✓ for General Alerts
* **When** a product update or newsletter is sent
* **Then** the user receives an email with the content of the update or newsletter.

**Scenario 2: Email disabled**

* **Given** the user has Email ✗ for General Alerts
* **When** a product update or newsletter is sent
* **Then** no notification is delivered.

---