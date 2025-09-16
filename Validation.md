---

# 📑 Validation Requirements Specification

## 1. General Principles

* **Consistency**: Rules must be applied at **frontend (UI)**, **backend (API)**, and **database (DB)** levels.
* **Feedback**: Invalid inputs must show **clear, user-friendly error messages**.
* **Security**: Block malicious input (XSS, SQL injections, oversized payloads).
* **Performance**: Validation reduces unnecessary server calls and broken layouts.

---

## 2. Field-Level Validation Rules

### 2.1 Name

* **Type:** String
* **Min length:** 1 (cannot be empty)
* **Max length:** 50
* **Allowed characters:** Letters, spaces, `-`, `'`
* **Disallowed:** `<`, `>`, `{}`, `@`, `%`, etc.
* **Trimmed:** Leading/trailing spaces removed
* **Example error:**

  > `Name must be between 1 and 50 characters, letters only.`

---

### 2.2 Username (Handle)

* **Type:** String
* **Format:** `^[a-z0-9._-]+$` (lowercase letters, numbers, `.`, `_`, `-`)
* **Min length:** 3
* **Max length:** 30
* **Unique:** Must be unique across system
* **Case-insensitive uniqueness:** `Roman` = `roman`
* **Trimmed:** Yes
* **Example error:**

  > `Username must be 3–30 characters, only lowercase letters, numbers, '.', '_' or '-' are allowed.`

---

### 2.3 Works At (Organization)

* **Type:** String
* **Optional:** Yes
* **Min length:** 2
* **Max length:** 100
* **Allowed characters:** Letters, numbers, spaces, `-`, `&`, `,`, `.`
* **Example error:**

  > `Organization name must be between 2 and 100 characters.`

---

### 2.4 Bio / Description

* **Type:** Multiline string
* **Optional:** Yes
* **Max length:** 500
* **Security:** Strip HTML/JS injection attempts
* **Example error:**

  > `Bio cannot exceed 500 characters.`

---

### 2.5 Email

* **Type:** String
* **Format:** Must be valid email (RFC 5322)
* **Max length:** 254
* **Unique:** Yes
* **Example error:**

  > `Please enter a valid email address.`

---

### 2.6 Social Links (Twitter, GitHub, LinkedIn, etc.)

* **Type:** URL
* **Optional:** Yes
* **Format:** Must match domain (e.g., `twitter.com/username`)
* **Max length:** 200
* **Example error:**

  > `Please enter a valid Twitter link.`

---

### 2.7 Skills / Tags

* **Type:** Array of strings
* **Min items:** 1
* **Max items:** 20
* **Max length per item:** 30
* **Allowed characters:** Letters, numbers, spaces, `-`
* **Example error:**

  > `Each skill must be under 30 characters, maximum 20 skills allowed.`

---

## 3. System-Wide Constraints

1. **Required fields** validated before DB write.
2. **Unique fields** (email, username) checked with safe transactions.
3. **Inputs** trimmed & normalized before save.
4. **Error messages** consistent across UI, API, logs.
5. **i18n support**: All messages must be translatable.

---

## 4. Validation Best Practices

### Frontend

* Real-time inline validation.
* Prevents submission with invalid data.

### Backend

* Treat frontend as untrusted → always revalidate.
* Reject invalid payloads with **HTTP 400**.

### Database

* Apply strict constraints:

  * `VARCHAR(length)`
  * `NOT NULL`
  * `UNIQUE`
  * `CHECK` conditions

---
