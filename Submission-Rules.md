---

# 📄 Submission Rules – User Story & Requirements

---

## 1. Background & Problem Statement

Currently, submission rules for contributor applications are **hardcoded** and not configurable by sponsors.

Problems:

* **Sponsors** cannot control how many times contributors may submit.
* **Contributors** lack clarity on when they can resubmit.

---

## 2. User Stories

### Sponsor

As a **Sponsor**,
I want to **configure how many times a contributor can submit to my listing**,
so that I can **control the submission flow and review process**.

### Contributor

As a **Contributor**,
I want to **clearly understand if and when I can submit again**,
so that I know whether I should wait for review or can act immediately.

---

## 3. Feature Scope

### 3.1 Sponsor View

* **Location:** Listing Creation → Application Form → Settings tab
* **Control:** `Submission Limit` dropdown

Options:

1. **Only one submission**
2. **Multiple submissions**

   * If selected → show **Multiple Submission Rules**:

     * **Immediately** – contributors can resubmit anytime.
     * **After review** – contributors can resubmit only after approval/rejection (Sponsorship only).

* **Availability by type:**

  * *Bounty, Project* → Only “Immediately” available.
  * *Sponsorship* → Both “Immediately” and “After review”.

* **Edit flow:**

  * Submission rule cannot be changed after listing creation.
  * Field is read-only in edit mode.

---

### 3.2 Contributor View

* **Location:** Listing Details page
* UI changes depending on sponsor’s configuration.

#### Scenarios:

1. **First submission (any rule)**

   * Show only **Submit Now** button.

2. **Only one submission**

   * After submission → **Submit Now** replaced with **Edit Submission**.
   * Only *New* submissions editable.

3. **Multiple submissions → Immediately**

   * After submission → show:

     * **Submit Now** (new submission modal).
     * **Edit Submissions** (list of all submissions with statuses).

4. **Multiple submissions → After review (Sponsorship only)**

   * After submission → show:

     * **Edit Submissions**.
     * **Submit Now** → opens restriction modal:

       * **Title:** `You Have a Submission Under Review`
       * **Description:** `You’ll be able to send a new one once it’s either approved or rejected.`
   * After review → contributor can submit again.

---

## 4. Acceptance Criteria

### Sponsor-Side

* [ ] Submission Limit dropdown visible in **Settings** tab.
* [ ] Options: *Only one submission*, *Multiple submissions*.
* [ ] Default value = *Only one submission*.
* [ ] Multiple submissions expands rules section.
* [ ] Rule availability:

  * Bounty/Project → only *Immediately*.
  * Sponsorship → *Immediately* and *After review*.
* [ ] Submission rule is saved in listing metadata.
* [ ] Rule persists when listing reopened.
* [ ] Rule is read-only in edit mode.
* [ ] Invalid/empty rule values rejected by system.

### Contributor-Side

* [ ] No submissions → only **Submit Now** shown.
* [ ] *Only one submission* → after submission, only **Edit Submission** remains.
* [ ] *Multiple submissions – Immediately* → **Submit Now** and **Edit Submissions** both visible.
* [ ] *Multiple submissions – After review (Sponsorship)*:

  * After first submission, **Submit Now** opens restriction modal.
  * Modal text matches requirements.
  * After review, new submissions allowed.
* [ ] Edit Submissions modal always shows correct statuses (New / Approved / Rejected).
* [ ] Only *New* submissions editable.

---

## 5. Out of Scope

* Changes to submission review workflows.
* Notifications about submission eligibility.
* Bulk/batch submission management.

---

## 6. Non-Functional Requirements

* Consistent across all listing types.
* Must support dynamic updates (no page refresh).
* Validation occurs on both frontend and backend.

---
