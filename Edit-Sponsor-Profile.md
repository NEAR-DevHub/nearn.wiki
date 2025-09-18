---

# 📄 Edit Sponsor Profile – Flow & Requirements

## 🎯 Main User Story

**As a Sponsor, I want to edit my entity profile by updating information about my organization, so that the NEARN platform reflects the most accurate, verified, and discoverable information to Talents.**

---

## 📋 Editable Fields

### Sponsor Information Tab

| Field                 | Requirement / Notes                                                             |
| --------------------- | ------------------------------------------------------------------------------- |
| Entity Name           | Mandatory – text input                                                          |
| Entity Username       | Mandatory – unique value                                                        |
| Legal Name            | Mandatory – text input; official legal entity name                              |
| Entity Logo           | Mandatory – JPEG, PNG, WebP up to 5 MB; optimal 200x200px                       |
| Entity Cover (Banner) | Optional – JPEG, PNG, WebP up to 10 MB; optimal 848x200px                       |
| Industry              | Mandatory – select from list                                                    |
| Short Bio             | Mandatory – up to 180 characters                                                |
| About Us              | Optional – longer description and links                                         |
| Website URL           | Mandatory – valid URL                                                           |
| Additional Socials    | Optional – valid URLs for website, Discord, GitHub, LinkedIn, Telegram, Twitter |

### Integrations Tab

| Integration   | Description                                                             |
| ------------- | ----------------------------------------------------------------------- |
| n8n           | Workflow automation; automate NEARN data with n8n components            |
| NEAR Treasury | On-chain payments; create payment proposals and track submission status |

---

## ✅ Acceptance Criteria – Sponsor Information

### Entity Name

* **Given** the Sponsor edits the entity name,
  **When** saving,
  **Then** the new entity name is stored and displayed.

* **Given** the field is empty,
  **When** saving,
  **Then** the system prevents saving and shows a validation message.

---

### Entity Username

* **Given** the Sponsor edits to a unique entity username,
  **When** saving,
  **Then** it is updated in the system.

* **Given** the username is already taken,
  **When** saving,
  **Then** the system prevents saving and requires a unique username.

* **Given** the field is empty,
  **When** saving,
  **Then** the system prevents saving and shows a validation message.

---

### Legal Name

* **Given** the Sponsor enters the legal name,
  **When** saving,
  **Then** it is stored and displayed.

* **Given** the field is empty,
  **When** saving,
  **Then** the system prevents saving and shows a validation message.

---

### Entity Logo

* **Given** the Sponsor uploads a valid Entity Logo (JPEG, PNG, WebP, ≤5 MB, optimal 200x200px),
  **When** saving,
  **Then** it is stored and displayed.

* **Given** the Entity Logo is missing or invalid,
  **When** saving,
  **Then** the system prevents saving and shows a validation message.

---

### Entity Cover (Banner)

* **Given** the Sponsor uploads a valid Entity Cover (JPEG, PNG, WebP, ≤10 MB, optimal 848x200px),
  **When** saving,
  **Then** it is stored and displayed.

* **Given** the Entity Cover is missing or invalid,
  **When** saving,
  **Then** the system allows profile update (optional field), but invalid format triggers an error.

---

### Industry

* **Given** the Sponsor selects an industry,
  **When** saving,
  **Then** it is stored and displayed.

* **Given** no industry is selected,
  **When** saving,
  **Then** the system prevents saving and shows a validation message.

> Reference: [\[Industry List\]](https://github.com/NEAR-DevHub/nearn/wiki/Industry-List)

---

### Short Bio

* **Given** the Sponsor enters a bio (≤180 chars),
  **When** saving,
  **Then** it is stored and displayed.

* **Given** the bio exceeds 180 characters,
  **When** saving,
  **Then** the system prevents saving and shows an error.

* **Given** the bio is empty,
  **When** saving,
  **Then** the system prevents saving and shows a validation message.

---

### About Us

* **Given** the Sponsor enters additional description and links,
  **When** saving,
  **Then** it is stored and displayed.

* **Given** no About Us information is provided,
  **When** saving,
  **Then** the profile update succeeds.

---

### Website URL

* **Given** the Sponsor provides a valid URL,
  **When** saving,
  **Then** it is stored and displayed.

* **Given** the URL is invalid or empty,
  **When** saving,
  **Then** the system prevents saving and shows a validation error.

---

### Additional Socials

* **Given** valid social links are entered,
  **When** saving,
  **Then** they are stored and displayed.

* **Given** invalid links are entered,
  **When** saving,
  **Then** the system prevents saving and shows an error.

* **Given** no additional links are provided,
  **When** saving,
  **Then** the profile update succeeds.

> Reference: [\[Socials\]](https://github.com/NEAR-DevHub/nearn/wiki/Socials)

---

## ✅ Acceptance Criteria – Integrations Tab

* **Given** the Sponsor requests access to n8n integration,
  **When** approved,
  **Then** the integration is linked to their profile.

* **Given** the Sponsor connects NEAR Treasury,
  **When** approved,
  **Then** the connection is active and can create proposals from submissions.

* **Given** the Sponsor has not connected an integration,
  **When** saving the profile,
  **Then** the profile update succeeds without requiring integration setup.

---

## ✅ Save/Update Profile

* **Given** all required fields are valid,
  **When** clicking “Update Profile,”
  **Then** the system saves the updated profile successfully and reflects changes in the Sponsor dashboard.

* **Given** one or more required fields are invalid or empty,
  **When** clicking “Update Profile,”
  **Then** the system prevents saving and highlights the specific validation errors.

---
