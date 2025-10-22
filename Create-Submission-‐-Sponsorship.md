---

# **Create Sponsorship Submission — Functional Specification**

## **1. Overview**

The **Create Sponsorship Submission** flow enables **Talents** to apply for a published **Sponsorship** created by a **Sponsor** within the **NEARN ecosystem**.

This flow functions as a **grant submission mechanism**, where Sponsors fund Talents’ projects, deliverables, or initiatives using blockchain tokens.

The Sponsorship Submission allows Talents to:

* Specify their **requested grant amount**
* Select a **payout token** (if multiple are supported)
* Provide **optional links or context**
* Confirm their **NEAR wallet address**

> **Note:** Talents do *not* submit work during application. Work begins only after **Sponsor approval**.

---

## **2. Preconditions**

| Condition                  | Description                                                 |
| -------------------------- | ----------------------------------------------------------- |
| **Sponsorship Status**     | Must be `In Progress`.              |
| **Submissions Window**     | Sponsorship must be open for submissions.                   |
| **Authentication**         | Talent must be logged in with a verified NEAR wallet.       |
| **Eligibility (optional)** | Additional rules (region, role, or verification) may apply. |

---

## **3. Access Flow**

1. Open a **Sponsorship Overview Page**.
2. Click **“Submit Now”** → opens the **Submit Sponsorship Modal**.
3. Complete and submit the form with all required details.

---

## **4. Form Structure**

| Field                            | Required    | Description                                                                                                                                                                                                                      |
| -------------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Link to Your Proposal / Work** | ❌ Optional  | Optional link or background material related to the proposal.                                                                                                                                                                    |
| **Amount**                       | ✅ Yes       | Required field for Talent to specify grant amount. If Sponsorship allows **Any Token**, Talent enters the amount in **USD**, which will be converted to the chosen token using the **current exchange rate** at submission time. |
| **Currency / Token Selection**   | ✅ Yes       | - If **Any Token**, Talent may choose one from `[USDT, USDC, AURORA, NEAR, JAMBO]`.<br>- If **Specific Token**, selector is locked.                                                                                              |
| **Anything Else?**               | ❌ Optional  | Free text field for extra notes or links.                                                                                                                                                                                        |
| **NEAR Wallet Address**          | ✅ Prefilled | Prefilled from profile; editable before submission.                                                                                                                                                                              |

---

## **5. Submission Flow**

| Step  | Description                                                                        |
| ----- | ---------------------------------------------------------------------------------- |
| **1** | Talent fills all required fields.                                                  |
| **2** | Click **Submit Now**.                                                              |
| **3** | Frontend validates amount, token, and wallet format.                               |
| **4** | `POST` request to: `https://nearn-app-staging.onrender.com/api/submission/create/` |
| **5** | Backend stores submission in DB.                                                   |
| **6** | Exchange rate snapshot applied for token conversion.                               |
| **7** | Response: `200 OK` → modal closes.                                                 |
| **8** | Toast: “Submission created successfully.”                                          |
| **9** | Entry appears under Sponsor’s **Submissions tab**.                                 |

---

### **Example Payload**

```json
{
  "ask": 1200,
  "token": "USDC",
  "eligibilityAnswers": [],
  "isGodMode": false,
  "link": "",
  "listingId": "e421b3ac-0c8f-46b8-93e5-cac42d63df12",
  "otherInfo": "Would like to focus on community growth initiative",
  "tweet": ""
}
```

---

## **6. Business Rules & Validations**

| ID                  | Rule                                                                                                                                                         |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **BR-01**           | Link is optional; must start with `http` or `https` if provided.                                                                                             |
| **BR-02**           | Amount required; must be numeric and > 0.                                                                                                                    |
| **BR-03**           | Token selection mandatory per Sponsorship type.                                                                                                              |
| **BR-04** | For **Any Token**, entered USD amount is converted to token equivalent at submission time using current rate. Both original and converted values are stored. |
| **BR-05**           | For **Specific Token**, only that token is selectable.                                                                                                       |
| **BR-06**           | Wallet must match valid NEAR format (e.g., `username.near`).                                                                                                 |
| **BR-07**           | Sponsorship must be in a valid active state.                                                                                                                 |
| **BR-08** | Conversion snapshot is locked for consistent Sponsor–Talent display.                                                                                         |
| **BR-09**           | All fields sanitized before submission.                                                                                                                      |
| **BR-10**           | All provided URLs must be public and valid.                                                                                                                  |

---

## **7. Error Handling**

| Error                   | Condition           | Message                                                    |
| ----------------------- | ------------------- | ---------------------------------------------------------- |
| **Missing Amount**      | Field empty/invalid | “Enter a valid amount.”                                    |
| **Invalid Token**       | Token not allowed   | “Please select a valid token.”                             |
| **Conversion Error**    | Rate fetch failed   | “Unable to fetch token conversion rate. Please try again.” |
| **Invalid Link**        | Bad URL             | “Please enter a valid URL.”                                |
| **Unauthorized Talent** | Not logged in       | “You must log in with your NEAR wallet to apply.”          |
| **Sponsorship Closed**  | Invalid status      | “Submissions are not accepted for this sponsorship.”       |
| **API / Network Error** | Backend issue       | “Something went wrong. Please try again.”                  |

---

## **8. Post-Submission Behavior**

| Component             | Behavior                                            |
| --------------------- | --------------------------------------------------- |
| **Modal**             | Closes automatically on success.                    |
| **Toast**             | “Submission created successfully.”                  |
| **Database**          | Stores amount, token, and conversion rate snapshot. |
| **Activity Log**      | Logs: “Talent applied for Sponsorship {title}.”     |
| **Sponsor Dashboard** | Displays token and USD equivalent.                  |
| **Submission Status** | Set to **New (Pending Review)**.                    |
| **Multi-Winner**      | Multiple submissions can be approved.               |

---

## **9. Acceptance Criteria (GIVEN–WHEN–THEN)**

### **Scenario 1: Successful Submission**

**Given** Sponsorship is active
**And** Talent is logged in with NEAR wallet
**And** valid amount and token are entered
**When** Submit Now is clicked
**Then** submission is created
**And** toast message shown
**And** appears in Sponsor dashboard.

---

### **Scenario 2: Invalid Amount**

**Given** Amount field is blank or non-numeric
**When** Submit Now is clicked
**Then** validation blocks submission
**And** error “Enter a valid amount.” appears.

---

### **Scenario 3: Any Token (Conversion Applied)**

**Given** Sponsorship allows Any Token
**When** Talent enters USD amount and selects token
**Then** system converts amount using exchange rate
**And** stores both values.

---

### **Scenario 4: Specific Token**

**Given** Sponsorship uses fixed token (e.g., USDT)
**When** form is submitted
**Then** selector is locked
**And** only amount field is editable.

---

### **Scenario 5: Unauthorized Talent**

**Given** user not logged in
**When** Submit Now is clicked
**Then** “You must log in with your NEAR wallet to apply.”

---

### **Scenario 6: API Failure**

**Given** valid form
**When** backend request fails
**Then** “Something went wrong. Please try again.”
**And** submission not created.

---
