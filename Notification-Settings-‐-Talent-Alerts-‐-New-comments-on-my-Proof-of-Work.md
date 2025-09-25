---

📄 **Notification Settings – Talent Alerts**

**Event:** New Comments & Likes on My Proof of Work

🎯 **User Story**
As a Talent, I want to receive notifications when someone comments on or likes my Proof of Work portfolio item, so that I can monitor engagement, respond to feedback, and understand how others interact with my work.

📋 **Business Logic (Actual Flow)**
When a user (Talent or Sponsor) interacts with a Proof of Work (PoW) item:

1. The system identifies the PoW owner (Talent).
2. Checks the owner’s notification preferences for **Proof of Work Interactions**.
3. Sends a notification based on the interaction type (`newCommentOnProofOfWork` or `newLikeOnProofOfWork`) and enabled channels.

**Supported Events:**

* `newCommentOnProofOfWork` → A Sponsor or another Talent adds a new comment.
* `newLikeOnProofOfWork` → A Sponsor or another Talent likes the PoW item.

**Recipients:**

* The Talent who owns the Proof of Work that received the comment or like.

**Channel Rules:**

* **Email = true** → System sends an email notification for each new comment or like.
* **In-App = true** → System creates an in-app notification in the Notification Center for each new comment or like.

---

✅ **Acceptance Criteria (Merged for Comments & Likes)**

**Scenario 1: Both channels enabled**

* **Given** Talent has Email ✓ and In-App ✓ for Proof of Work Notifications
* **When** another user comments on **or** likes their Proof of Work
* **Then** the Talent receives an email notification containing the interaction details
* **And** sees a new in-app notification in the Notification Center.

**Scenario 2: Email only enabled**

* **Given** Talent has Email ✓ and In-App ✗ for Proof of Work Notifications
* **When** another user comments on **or** likes their Proof of Work
* **Then** the Talent receives an email notification containing the interaction details
* **And** no in-app notification is created.

**Scenario 3: In-App only enabled**

* **Given** Talent has Email ✗ and In-App ✓ for Proof of Work Notifications
* **When** another user comments on **or** likes their Proof of Work
* **Then** the Talent sees a new notification in the Notification Center
* **And** no email notification is sent.

**Scenario 4: Both channels disabled**

* **Given** Talent has Email ✗ and In-App ✗ for Proof of Work Notifications
* **When** another user comments on **or** likes their Proof of Work
* **Then** no notification is delivered.

---
