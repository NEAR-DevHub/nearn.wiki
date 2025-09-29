---

# 📄 Create Bounty – Business Documentation

## 🎯 Main User Story

**As a** Sponsor, 
**I want to** create and publish a **Bounty listing** by filling in title, description, rewards, deadline, skills, contact info, application form, and publishing settings, 
**so that** **Contributors can discover it, submit work, and I can select winners securely**.

---

## 📋 Acceptance Criteria

### **1. Listing Title**

* [ ] Field is **required**.
* [ ] Max length = **100 symbols** (counter visible).
* [ ] Empty or >100 chars → error message.

---

### **2. Description**

* [ ] Field is **required**.
* [ ] Must be a **textarea** with multiline input support.
* [ ] Empty description → error message.

---

### **3. Reward Setup**

* [ ] Sponsor must select a **payment token** (NEAR, USDT, USDC, sponsor token).
* [ ] At least **1 prize position** required:

  * `1st place` → mandatory.
  * `2nd–10th place` → optional.
* [ ] Optional **Bonus Prize(s):**

  * Can add from **1 to 500 bonus slots**.
  * Each bonus can have **any value**.
  * Example: `500 bonuses x 100 USDT each`.
* [ ] Validation ensures reward >0 for each prize/bonus.

---

### **4. Deadline**

* [ ] Field is **required**.
* [ ] Allowed range = **tomorrow → 3 months future**.
* [ ] Past date → error.
* [ ] After deadline, system **automatically closes submissions**.

---

### **5. Skills Needed**

* [ ] Field is **required** (at least 1 skill must be selected).
* [ ] Skills can be chosen from pre-defined list.
* [ ] Selected skills displayed as tags.

---

### **6. Point of Contact**

* [ ] Field is **required**.
* [ ] Accepted formats:

  * **Email** → standard regex validation.
  * **TG/X** → must start with `@` or valid URL.
* [ ] Invalid input → error message.

---

### **7. Application Form (Optional)**

* [ ] Sponsor can add **questions** (required or optional).
* [ ] Contributors must answer required questions to submit.
* [ ] **Preview mode** available → shows how the form will look for Contributors.
* [ ] **Submission Limit Settings:**

  * `Only 1 submission per contributor`.
  * `Multiple submissions (immediately allowed)`.

---

### **8. Continue Action**

* [ ] Clicking **Continue** validates all required fields.
* [ ] If errors exist → highlight missing/invalid fields.
* [ ] If all valid → go to **Publish step**.

---

### **9. Publish Listing**

* [ ] Sponsor chooses **Visibility:**

  * Public → visible in Global feed.
  * Private → only accessible by direct link.
* [ ] **Geo-locking:**

  * Global (default).
  * Restrict to selected countries.
* [ ] **Custom URL (slug):**

  * Default auto-generated.
  * Sponsor may edit slug before publishing.
  * Example: `https://nearn-app-staging.onrender.com/listing/doc-b`.
* [ ] Tap **Publish** → Listing goes live in Opportunities Feed.

---

## 🚦 Success Criteria

* [ ] Bounty is created with correct rewards, deadlines, skills, and form settings.
* [ ] Contributors can view the bounty in feed (if public) or via direct link (if private).
* [ ] Contributors can submit according to submission limit.
* [ ] System enforces geo-locking if applied.
* [ ] Sponsor can select winners and distribute rewards after deadline.

---
