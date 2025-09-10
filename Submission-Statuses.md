
---

# 📄 Submission Statuses – Contributor Permissions & Logic

---

## 1. Overview

Each submission created by a contributor has a **status** that defines its current state in the review/payment process.
Statuses also determine whether the contributor can **edit** the submission or **create new submissions**.

This page describes the **rules and permissions** for each status.

---

## 2. Submission Statuses

### **New**

* Sponsor action is required.
* Submission **can be edited** by the contributor.
* Editable even **after listing deadline**.
* Once status changes, submission becomes locked.

---

### **Reviewed**

* Sponsor action is required.
* Submission is **locked**.
* Contributor cannot edit.

---

### **Shortlisted**

* Sponsor has shortlisted the submission.
* Submission is **locked**.
* Contributor cannot edit.

---

### **Spam**

* Submission marked as spam.
* Submission is **locked**.
* Contributor is **blocked from creating new submissions** to this listing.

---

### **Rejected**

* Submission has reached a **final state**.
* Submission is **locked**.
* Contributor **can create a new submission** (if allowed by sponsor’s submission rules).

---

### **Approved**

* Submission approved, awaiting sponsor payment.
* Submission is **locked**.
* Contributor cannot edit.

---

### **Paid**

* Submission has reached a **final state**.
* Submission is **locked**.
* Contributor **can create a new submission** (if allowed by sponsor’s submission rules).

---

## 3. Integration with Submission Rules

* **Only one submission**

  * Even if Rejected or Paid → no new submissions allowed.

* **Multiple submissions – Immediately**

  * Contributors may submit again at any time (except if flagged as Spam).

* **Multiple submissions – After review (Sponsorship only)**

  * Contributors can only resubmit if their previous submission has reached a **final state**:

    * Rejected
    * Approved
    * Paid

---

## 4. Acceptance Criteria

* [ ] Submissions in **New** status are editable by contributor.
* [ ] Submissions in **Reviewed / Shortlisted / Approved** are locked.
* [ ] Submissions in **Spam** block contributor from sending new submissions for that listing.
* [ ] Submissions in **Rejected / Paid** allow contributor to create new submissions (depending on sponsor’s rules).
* [ ] Status rules override listing deadline (New remains editable after deadline).

---

📌 Related Documentation:

* [[Submission Rules](https://github.com/NEAR-DevHub/nearn/wiki/Submission-Rules)](./Submission-Rules)

---
