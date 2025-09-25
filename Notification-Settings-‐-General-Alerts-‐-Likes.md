---

📄 **Notification Settings – General Alerts**

**Event:** Likes

---

🎯 **User Story**
As a user, I want to receive notifications when someone likes my content (Proof of Work, comment, or submission), so that I can see who engages with my work and track interactions.

---

📋 **Business Logic (Actual Flow)**

When a user likes content:

1. The system identifies the **content owner by username**.
2. Checks the owner’s **General Alerts – Likes** settings.
3. Sends a notification based on enabled channels.

**Supported Events / Content Types:**

| Event                     | Code               | Trigger                                                     | Recipient                                         |
| ------------------------- | ------------------ | ----------------------------------------------------------- | ------------------------------------------------- |
| **Like on Proof of Work** | `likeProofOfWork`  | A user likes a Talent’s Proof of Work portfolio item.       | PoW owner (by username)                           |
| **Like on Comment**       | `likeComment`      | A user likes another user’s comment in a public discussion. | Comment author (by username)                      |
| **Like on Submission**    | `likeSubmission`   | A user likes another user’s submission.                     | Submission owner (by username)                    |
| **Like on Internal Note** | `likeInternalNote` | A user likes a note in Internal Notes.                      | Only internal users (Sponsor, Team Member, Admin) |

---

📨 **Recipients:**

* Owner of the liked content (username).
* Internal Notes likes are **only for internal users**; external talents never receive them.

---

📬 **Channel Rules:**

* **Email = true** → System sends email notification.
* **In-App = true** → System creates an in-app notification in the Notification Center.

---

✅ **Acceptance Criteria**

**Scenario 1: Both channels enabled**

* **Given** the user has Email ✓ and In-App ✓ for Likes Notifications
* **When** another user likes their content (PoW, comment, or submission)
* **Then** the user receives an email notification with liker username and content type
* **And** sees an in-app notification.

**Scenario 2: Email only enabled**

* **Given** the user has Email ✓ and In-App ✗
* **When** another user likes their content
* **Then** the user receives an email notification
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** the user has Email ✗ and In-App ✓
* **When** another user likes their content
* **Then** the user sees an in-app notification
* **And** no email notification is sent.

**Scenario 4: Both channels disabled**

* **Given** the user has Email ✗ and In-App ✗
* **When** another user likes their content
* **Then** no notification is delivered.

---

📎 **Additional Rules & Notes**

* Notifications must include: liker username, content type (PoW, comment, submission), snippet/title, and a direct link to the content.
* Users do **not** receive notifications for liking their own content.
* Internal Notes likes trigger notifications **only for internal users** (Sponsor, Team Member, Admin). External talents never see internal note likes.
* Multiple likes in a short period trigger separate notifications; future enhancement may allow batching.

---