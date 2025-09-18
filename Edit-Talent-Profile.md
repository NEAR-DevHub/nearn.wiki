# 📄 Talent (Contributor) – Profile Editing Flow

## 🎯 Main User Story

**As a Talent (Contributor), I want to edit and update my profile information (personal info, socials, work, skills, and privacy settings), so that:**

* My profile remains accurate and relevant
* Sponsors can discover me based on my latest information
* I can control how much of my information is visible to the public

---

## 📋 Editable Fields

### PERSONAL INFO

| Field           | Requirement                                                                               |
| --------------- | ----------------------------------------------------------------------------------------- |
| Profile Picture | **Mandatory** – must always exist; replaceable; JPEG, PNG, WebP; ≤ 5MB; optimal 200x200px |
| Username        | **Mandatory** – must remain unique; cannot be empty                                       |
| Name            | **Mandatory** – free text, cannot be empty                                                |
| One-Line Bio    | **Optional** – max 180 characters                                                         |
| NEAR Wallet     | **Mandatory** – must be a valid NEAR wallet address                                       |

---

### SOCIALS

| Field     | Requirement                                                          |
| --------- | -------------------------------------------------------------------- |
| Discord   | Optional                                                             |
| GitHub    | Optional                                                             |
| LinkedIn  | Optional                                                             |
| Telegram  | Optional                                                             |
| Twitter/X | Optional                                                             |
| Website   | Optional                                                             |
| **Rule**  | At least **one valid social link** must always remain in the profile |

---

### WORK

| Field                                  | Requirement                                                            |
| -------------------------------------- | ---------------------------------------------------------------------- |
| Areas of Web3 Interest                 | **Optional** – single or multi-select from predefined list             |
| Community Affiliations                 | **Optional** – multi-select from predefined list                       |
| Work Experience (Pick Your Experience) | **Optional** – predefined levels (e.g., Junior, Mid, Senior)           |
| Location                               | **Mandatory** – must be selected (from autocomplete or list)           |
| Familiarity with Web3                  | **Optional** – predefined levels                                       |
| Work Preference (Type of Work)         | **Optional** – predefined list (full-time, part-time, freelance, etc.) |
| Current Employer                       | **Optional** – free text                                               |
| Proof of Work (Projects)               | **Optional** – add one or more projects                                |

---

### SKILLS

| Field         | Requirement                                                                                                                           |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Skills        | **Mandatory** – at least one skill must be selected from the predefined taxonomy (Backend, Frontend, Blockchain, UI/UX, Mobile, etc.) |
| Notifications | The platform sends notifications based on selected skills                                                                             |

---

### PRIVACY

| Field                | Requirement                                                                                                                                                                                                                                                                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Keep my info private | **Optional** – boolean toggle (on/off). <br><br>When enabled: <br> • Detailed profile information and work history are hidden from the **public profile page**. <br> • Username and profile picture remain visible in public interactions (comments, submissions). <br> • Sponsors always see the **full profile** when the Talent applies. |

---

### ACTIONS

| Action         | Requirement                                                                 |
| -------------- | --------------------------------------------------------------------------- |
| Update Profile | Saves changes if all mandatory validations are met; prevents save otherwise |

---

## ✅ Acceptance Criteria

### 1️⃣ Profile Picture

* **Given** the Talent has an existing profile picture
  **When** they upload a new valid image (JPEG/PNG/WebP ≤ 5MB, 200x200px recommended)
  **Then** the old picture is replaced, and the new one is stored and displayed

* **Given** the Talent deletes their picture and does not upload a new one
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

---

### 2️⃣ Username

* **Given** the Talent edits their username to a unique value
  **When** they save
  **Then** the updated username is stored and displayed

* **Given** the Talent uses an already taken username
  **When** they try to save
  **Then** the system prevents saving and shows a uniqueness error

* **Given** the Talent clears the username
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

---

### 3️⃣ Name

* **Given** the Talent edits their name
  **When** they save
  **Then** the updated name is stored and displayed

* **Given** the Talent clears the name field
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

---

### 4️⃣ One-Line Bio

* **Given** the Talent enters text ≤ 180 characters
  **When** they save
  **Then** the bio is stored and displayed

* **Given** the Talent enters more than 180 characters
  **When** they try to save
  **Then** the system prevents saving and shows a character limit error

---

### 5️⃣ NEAR Wallet Address

* **Given** the Talent enters a valid wallet
  **When** they save
  **Then** it is validated and updated

* **Given** the Talent enters an invalid wallet
  **When** they save
  **Then** the system prevents saving and shows an error message

* **Given** the Talent clears the wallet field
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

---

### 6️⃣ Socials

* **Given** the Talent has at least one valid social link
  **When** they save
  **Then** the profile is updated with those socials

* **Given** the Talent edits a social link to invalid format
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

* **Given** the Talent removes all socials
  **When** they try to save
  **Then** the system prevents saving and requires at least one valid link

---

### 7️⃣ Work Information

* **Given** the Talent edits any work-related field (Interests, Affiliations, Work Experience, Location, Familiarity, Preferences, Employer, Proof of Work)
  **When** they save
  **Then** the updated values are stored and displayed

* **Given** the Talent clears Location
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

---

### 8️⃣ Skills

* **Given** the Talent selects at least one skill
  **When** they save
  **Then** the updated skills are stored and notifications are configured

* **Given** the Talent deselects all skills
  **When** they try to save
  **Then** the system prevents saving and shows a validation message

---

### 9️⃣ Privacy

* **Given** the Talent enables **“Keep my info private”**
  **When** their profile is displayed publicly
  **Then** detailed information and work history are hidden from the public profile page, but the Talent’s **username and profile picture** remain visible in comments, submissions, and other public interactions

* **Given** the Talent disables **“Keep my info private”**
  **When** their profile is displayed publicly
  **Then** all profile information (personal info, socials, work history, skills) is fully visible on their public profile page

---

### 🔟 Save Edited Profile (Final Completion)

* **Given** all mandatory fields are valid (Profile Picture, Username, Name, Wallet, Location, at least one Social, at least one Skill)
  **When** the Talent clicks **“Update Profile”**
  **Then** the system saves changes and reflects them in the profile

* **Given** any mandatory field is invalid or missing
  **When** the Talent clicks **“Update Profile”**
  **Then** the system prevents saving and highlights validation errors

---
