---

📄 **Notification Settings – General Alerts**

**Event:** Comment replies, pinned and tags

---

🎯 **User Story**
As a user, I want to receive notifications when someone replies to my comment, pins a comment in my submission, or tags me with `@username`, so that I can stay informed about relevant discussions and respond appropriately.

---

📋 **Business Logic (Actual Flow)**

The system monitors user interactions in both **public discussions** (listings, submissions, Proof of Work, etc.) and **Internal Notes** (restricted to internal users).

* For **public interactions**: notifications are delivered according to the user’s General Alerts settings.
* For **Internal Notes**: only internal users (Sponsors, Team Members, Admins) can receive notifications when tagged. External Talents never receive notifications from Internal Notes.

---

### Supported Events

| Event                       | Code            | Trigger                                                                                                                                          | Recipient               |
| --------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------- |
| **Comment Reply**           | `commentReply`  | A user replies to your comment in a public discussion.                                                                                           | Original comment author |
| **Pinned Comment**          | `commentPinned` | A Sponsor or Admin pins any comment in your submission discussion.                                                                               | Submission owner        |
| **User Mentioned / Tagged** | `userMentioned` | A user tags you with `@username` in: <br> • Public comment → all users <br> • Internal Notes → only internal users (Sponsor, Team Member, Admin) | Tagged user             |

---

📨 **Recipients:**

* Original comment author (for replies)
* Submission owner (for pinned comments)
* Tagged user (for mentions in public comments or Internal Notes if internal)

---

📬 **Channel Rules:**

* **Email = true** → Send email notification about the event.
* **In-App = true** → Create an in-app notification in the Notification Center.

---

✅ **Acceptance Criteria (Merged)**

**Scenario 1: Both channels enabled**

* **Given** the user has Email ✓ and In-App ✓ for General Alerts
* **When** a reply, pin, or mention occurs (public or internal, as allowed)
* **Then** the user receives an email with event details
* **And** sees an in-app notification in the Notification Center.

**Scenario 2: Email only enabled**

* **Given** the user has Email ✓ and In-App ✗
* **When** a reply, pin, or mention occurs
* **Then** the user receives an email notification
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** the user has Email ✗ and In-App ✓
* **When** a reply, pin, or mention occurs
* **Then** the user sees an in-app notification
* **And** no email is sent.

**Scenario 4: Both channels disabled**

* **Given** the user has Email ✗ and In-App ✗
* **When** a reply, pin, or mention occurs
* **Then** no notification is delivered.

---