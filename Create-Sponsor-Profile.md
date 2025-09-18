---

# 📄 Sponsor – Profile Creation Flow

## 🎯 Main User Story

**As a Sponsor, I want to complete my entity profile by providing information about myself and my organization, so that the NEARN platform can verify, personalize, and make my entity discoverable to Talents.**

---

## 📋 Required Fields

| Field              | Requirement                            |
| ------------------ | -------------------------------------- |
| Name               | Mandatory – text input                 |
| Username           | Mandatory – unique value               |
| Profile Picture    | Mandatory – JPEG, PNG, WebP up to 5 MB |
| Entity Name        | Mandatory – text input                 |
| Entity Username    | Mandatory – unique value               |
| Website URL        | Mandatory – valid URL                  |
| Legal Name         | Mandatory – text input                 |
| Entity Logo        | Mandatory – JPEG, PNG, WebP up to 5 MB |
| Industry           | Mandatory – selected from list         |
| Short Bio          | Mandatory – up to 180 characters       |
| Additional Socials | Optional – valid URLs                  |

---

## ✅ Acceptance Criteria

### About You – Name

* **Given** the Sponsor enters a name,
  **When** he saves the profile,
  **Then** the name is stored and displayed.

* **Given** the Sponsor leaves the name field empty,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation message.

---

### About You – Username

* **Given** the Sponsor enters a unique username,
  **When** he saves the profile,
  **Then** the username is stored and displayed.

* **Given** the Sponsor tries to use an already taken username,
  **When** he tries to save,
  **Then** the system prevents saving and requires a unique username.

* **Given** the Sponsor leaves the username empty,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation message.

---

### About You – Profile Picture

* **Given** the Sponsor uploads a profile picture,
  **When** it meets format/size requirements (JPEG, PNG, WebP, max 5 MB, optimal 200x200px),
  **Then** the image is stored and displayed in the profile.

* **Given** the Sponsor does not upload a profile picture,
  **When** he tries to save the profile,
  **Then** the system prevents saving and shows a validation message.

---

### About Entity – Entity Name

* **Given** the Sponsor enters an entity name,
  **When** he saves the profile,
  **Then** the entity name is stored and displayed.

* **Given** the Sponsor leaves the entity name empty,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation message.

---

### About Entity – Entity Username

* **Given** the Sponsor enters a unique entity username,
  **When** he saves the profile,
  **Then** the username is stored and displayed.

* **Given** the Sponsor tries to use an already taken entity username,
  **When** he tries to save,
  **Then** the system prevents saving and requires a unique username.

* **Given** the Sponsor leaves the entity username empty,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation message.

---

### About Entity – Website URL

* **Given** the Sponsor provides a valid website URL,
  **When** he saves the profile,
  **Then** the website is validated, stored, and displayed.

* **Given** the Sponsor enters an invalid website URL,
  **When** he tries to save,
  **Then** the system prevents saving and shows an error message.

* **Given** the Sponsor leaves the website URL empty,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation message.

---

### About Entity – Legal Name

* **Given** the Sponsor enters a legal name,
  **When** he saves the profile,
  **Then** the legal name is stored and displayed.

* **Given** the Sponsor leaves the legal name empty,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation message.

---

### About Entity – Entity Logo

* **Given** the Sponsor uploads an entity logo (JPEG, PNG, WebP, up to 5 MB, optimal 200x200px),
  **When** he saves the profile,
  **Then** the logo is stored and displayed.

* **Given** the Sponsor does not upload an entity logo,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation message.

---

### About Entity – Industry

* **Given** the Sponsor selects an industry from the list,
  **When** he saves the profile,
  **Then** the selected industry is stored and displayed.

* **Given** the Sponsor does not select an industry,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation message.

> Reference: [[Industry](https://github.com/NEAR-DevHub/nearn/wiki/Industry-List)]
---

### About Entity – Short Bio

* **Given** the Sponsor enters a short bio (up to 180 characters),
  **When** he saves the profile,
  **Then** the bio is stored and displayed.

* **Given** the Sponsor exceeds the 180 character limit,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation error.

* **Given** the Sponsor leaves the short bio empty,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation message.

---

### About Entity – Additional Socials

* **Given** the Sponsor provides additional valid social links (e.g., Twitter, LinkedIn, Discord),
  **When** he saves the profile,
  **Then** the links are stored and displayed.

* **Given** the Sponsor provides an invalid social link format,
  **When** he tries to save,
  **Then** the system prevents saving and shows a validation error.

* **Given** the Sponsor does not provide any additional social links (besides the required Website URL),
  **When** he saves the profile,
  **Then** the system still allows profile creation successfully.

> Reference: [[Socials](https://github.com/NEAR-DevHub/nearn/wiki/Socials)]

---

### ✅ Create Profile (Final Completion)

* **Given** the Sponsor has filled in all required fields (Name, Username, Profile Picture, Entity Name, Entity Username, Website, Legal Name, Entity Logo, Industry, Short Bio),
  **When** he clicks on “Create Sponsor,”
  **Then** the system saves the profile successfully and assigns the **Sponsor role** to the user.

* **Given** the Sponsor leaves at least one required field empty or invalid,
  **When** he clicks on “Create Sponsor,”
  **Then** the system prevents profile creation and shows specific validation errors for missing/invalid fields.

---
