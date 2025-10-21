---

# **Create Submission — Bounty**

## **1. Overview**

The **Create Submission for Bounty** flow enables Talents to submit their completed work for a published Bounty.
This is the core action through which Talents share deliverables, links, and supporting materials with Sponsors for review and potential rewards.

---

## **2. Preconditions**

| Condition               | Description                                                              |
| ----------------------- | ------------------------------------------------------------------------ |
| **Bounty Status**       | The Bounty must be **Created** and **Published**, or **In Progress**.    |
| **Submission Window**   | The Bounty must be in **Submission Opens** status.                       |
| **User Authentication** | The Talent must be logged in with a verified NEAR account.               |
| **Eligibility**         | The Talent must meet all listing eligibility requirements (e.g. Region). |
| **Talent Submission Rules**| Submission availability (e.g., “Submit Now”, “Edit Submission”) is determined by Sponsor-Side/Listing logic. See [Submission Rules](https://github.com/NEAR-DevHub/nearn/wiki/Submission-Rules#32-contributor-view)|
---

## **3. Access Flow**

1. Navigate to the **Bounty Profile** page.
2. Click **“Submit Now”** → the **Submit Bounty Modal** opens.

---

## **4. Form Structure (Modal Fields)**

| Field                       | Required    | Description                                                                                                      |
| --------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------- |
| **Link to Your Submission** | ✅ Yes       | Main work or project link (e.g., GitHub repo, website, document). Must be accessible to everyone.                |
| **Tweet Link**              | ❌ Optional  | Link to a related tweet (helps Sponsors discover work). May be skipped unless the Bounty explicitly requires it. |
| **Anything Else?**          | ❌ Optional  | Free text or additional links for context, demo, or explanation.                                                 |
| **NEAR Wallet Address**     | ✅ Prefilled | Wallet address where payment will be sent if the submission is approved. Editable via “Click here” link.         |

---

## **5. Submission Flow**

| **Step** | **Description**                                                                                                                                                                                                                                                                                                                                 |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1**    | Talent fills out all required and optional fields in the **Submit Bounty Modal**.                                                                                                                                                                                                                                                               |
| **2**    | Talent clicks **Submit**.                                                                                                                                                                                                                                                                                                                       |
| **3**    | Frontend validates required fields — the submission link is required and must begin with `http` or `https`.                                                                                                                                                                                                                                     |
| **4**    | On validation success, the frontend sends a `POST` request to the backend endpoint:<br>`https://nearn-app-staging.onrender.com/api/submission/create/`                                                                                                                                                                                          |
| **5**    | Example payload sent in the request (see below).
| **6**    | Backend creates a new submission record and stores it in the database.                                                                                                                                                                                                                                                                          |
| **7**    | Backend responds with **HTTP 200** confirming successful creation.                                                                                                                                                                                                                                                                              |
| **8**    | Modal closes automatically, and a confirmation message appears: *“Submission created successfully.”*                                                                                                                                                                                                                                            |
| **9**    | The submission becomes visible under the Bounty’s **Submissions tab** for Sponsor review.                                                                                                                                                                                                                                                       |

Step 5 — Example Payload
```{
  "listingId": "72ed67d5-3a11-4219-adf7-60a3d7f12ff2",
  "link": "aaa.aaa",
  "tweet": "",
  "otherInfo": "",
  "ask": null,
  "eligibilityAnswers": [
    {
      "question": "<p>gg</p>",
      "answer": ""
    }
  ],
  "isGodMode": false
}
```


---

## **6. Business Rules & Validations**

| Rule ID   | Description                                                            |
| --------- | ---------------------------------------------------------------------- |
| **BR-01** | The submission link is required and must begin with `http` or `https`. |
| **BR-02** | Tweet link must be a valid URL if provided.                            |
| **BR-03** | Each Talent can submit depends on Listing Submission Rules.            |
| **BR-04** | Wallet address must be a valid NEAR address format.                    |
| **BR-05** | Submission is blocked if the bounty status ≠ “Submission Opens”.       |
| **BR-06** | All fields are sanitized before API submission.                        |

---

## **7. Error Handling**

| Error Type                | Condition                     | UI Message                                          |
| ------------------------- | ----------------------------- | --------------------------------------------------- |
| Missing required link     | `link` field empty or invalid | “Add a valid link to continue.”                     |
| Invalid tweet URL         | Incorrect format              | “Please enter a valid tweet link.”                  |
| API error (500 / network) | Server-side failure           | “Something went wrong. Please try again.”           |
| Closed submission window  | Bounty not open               | “Submissions are currently closed for this bounty.” |

---

## **8. Post-Submission Behavior**

| Component                | Behavior                                                          |
| ------------------------ | ----------------------------------------------------------------- |
| **Modal**                | Closes automatically after successful submission.                 |
| **Notification / Toast** | Displays: “Submission created successfully.”                      |
| **Database / API**       | Creates a record in `submission` table.                           |
| **Activity Log**         | Logs event “User created a submission for Bounty {title}.”        |
| **Sponsor View**         | Submission appears under the Bounty’s Submissions tab for review. |
| **Status Logic**         | The submission enters the New state. See [Submission Statuses](https://github.com/NEAR-DevHub/nearn/wiki/Submission-Statuses#2-submission-statuses) for detailed status transitions and permissions. |

---

## **9. Acceptance Criteria (GIVEN – WHEN – THEN)**

### **Scenario 1: Successful Submission Creation**

* **Given** the bounty is published and in “Submission Opens” status

  * **And** the Talent is logged in with a valid NEAR account
* **When** the Talent enters a valid link in the “Link to Your Submission” field and clicks “Submit”
* **Then** the system creates a new submission via API and displays a confirmation message

  * **And** the submission appears in the Sponsor’s dashboard

---

### **Scenario 2: Missing Required Link**

* **Given** the “Link to Your Submission” field is empty
* **When** the Talent clicks “Submit”
* **Then** the system prevents submission

  * **And** displays an inline validation message: “Add a valid link to continue.”

---

### **Scenario 3: Invalid Tweet Link**

* **Given** the Talent enters a Tweet link not starting with `http` or not formatted as a valid URL
* **When** the Talent clicks “Submit”
* **Then** the system displays: “Please enter a valid tweet link.”

  * **And** the submission is not sent to the API

---

### **Scenario 4: Submission Window Closed**

* **Given** the bounty status is not “Submission Opens”
* **When** the Talent clicks “Submit Now”
* **Then** the modal is disabled or the system displays: “Submissions are currently closed for this bounty.”

---

### **Scenario 5: API Failure**

* **Given** the Talent entered valid data
* **When** the API request fails due to server or network issues
* **Then** the system shows an error toast: “Something went wrong. Please try again.”

  * **And** no submission record is created

---
