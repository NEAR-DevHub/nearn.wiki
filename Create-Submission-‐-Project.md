---

# **Create Submission — Project**

## **1. Overview**

The **Create Submission for Project** flow enables Talents to **apply for a published Project**.
This is the primary mechanism through which Talents submit their application, share deliverables, and provide supporting materials for review by the Project Owner.

> **Note:** Talents should **apply first**. Work should only start **once chosen by the Project Owner**, who may contact the Talent to assess fit before selecting the winner.

---

## **2. Preconditions**

| Condition               | Description                                                                                                                                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Project Status**      | The Project must be **Created**, **Active**, or **In Progress**.                                                                                                                                     |
| **Submission Window**   | The Project must be in **Submission Opens** status.                                                                                                                                                  |
| **User Authentication** | The Talent must be logged in with a verified NEAR account.                                                                                                                                           |
| **Eligibility**         | The Talent must meet all eligibility criteria defined in the Project scope.                                                                                                                          |
| **Submission Rules**    | Submission availability (e.g., “Apply Now”, “Edit Application”) is defined by Project logic. See [Submission Rules](https://github.com/NEAR-DevHub/nearn/wiki/Submission-Rules#32-contributor-view). |

---

## **3. Access Flow**

1. Navigate to the **Project Overview** page.
2. Click **“Apply Now”** → the **Submit Project Modal** opens.
3. Complete your application:

   * **Submit Your Application:** Apply first; work begins only if selected.
   * **Talent Assessment:** Sponsor may contact you to evaluate fit.
   * **Total Amount:** Enter the compensation you require to complete the Project.
   * **Anything Else:** Optional field to provide additional links, files, or information.
   * **NEAR Wallet Address:** Prefilled wallet for payment. Editable via “Click here”.

---

## **4. Form Structure (Modal Fields)**

| Field                           | Required    | Description                                                                                                  |
| ------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------ |
| **Link to Your Work**           | ✅ Yes       | Primary link to the deliverable (e.g., GitHub repo, live app, document). Must be accessible to the reviewer. |
| **Total Amount / Compensation** | ✅ Conditionally | Compensation requested to complete the project fully. Required only for Range or Variable payment types. Not displayed for Fixed payment type.                                      |
| **Anything Else?**              | ❌ Optional  | Additional URLs, files, or notes (e.g., videos, screenshots, reports, technical clarifications).             |
| **NEAR Wallet Address**         | ✅ Prefilled | Destination wallet for reward distribution. Editable via “Click here” link if needed.                        |

---

## **5. Submission Flow**

| **Step** | **Description**                                                                                                                       |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **1**    | Talent fills out all required and optional fields in the **Submit Project Modal**.                                                    |
| **2**    | Talent clicks **Submit**.                                                                                                             |
| **3**    | Frontend validates required fields — **Link to Your Work** must start with `http` or `https`.                                         |
| **4**    | Upon validation success, frontend sends a `POST` request to backend: `https://nearn-app-staging.onrender.com/api/submission/create/`. |
| **5**    | Backend creates a **projectSubmission** record and stores it in the database.                                                         |
| **6**    | Backend responds with **HTTP 200** confirming successful creation.                                                                    |
| **7**    | Modal closes automatically, displaying: *“Submission created successfully.”*                                                          |
| **8**    | Submission becomes visible under Project’s **Submissions tab** for Project Owner review.                                              |

**Step 5 — Example Payload**

```json
{
  "ask": 444,
  "eligibilityAnswers": [
    {
      "answer": "true",
      "question": "<p>gg</p>"
    }
  ],
  "isGodMode": false,
  "link": "",
  "listingId": "2033f1e0-37a0-4dea-888c-c88e1546e1c1",
  "otherInfo": "",
  "tweet": ""
}
```

---

## **6. Business Rules & Validations**

| Rule ID   | Description                                                       |
| --------- | ----------------------------------------------------------------- |
| **BR-01** | The work link is required and must begin with `http` or `https`.  |
| **BR-02** | Supporting materials must be valid URLs if provided.              |
| **BR-03** | Each Talent can submit based on the Project’s Submission Rules.   |
| **BR-04** | Wallet address must be a valid NEAR address format.               |
| **BR-05** | Submission is blocked if Project status ≠ “Submission Opens”.     |
| **BR-06** | Total Amount must be a valid numeric value greater than 0.        |
| **BR-07** | All fields are sanitized before API submission.                   |
| **BR-08** | Attachments are optional but must be accessible via public links. |

---

## **7. Error Handling**

| Error Type                | Condition                          | UI Message                                          |
| ------------------------- | ---------------------------------- | --------------------------------------------------- |
| Missing required link     | `link` field empty or invalid      | “Add a valid work link to continue.”                |
| Invalid attachment URL    | Incorrect or inaccessible resource | “One or more attachment links are invalid.”         |
| Unauthorized user         | Talent not assigned to the Project | “You’re not authorized to submit for this project.” |
| Invalid Total Amount      | Amount not numeric or ≤ 0          | “Enter a valid compensation amount.”                |
| API error (500 / network) | Server-side failure                | “Something went wrong. Please try again.”           |

---

## **8. Post-Submission Behavior**

| Component                | Behavior                                                                                                                                                 |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Modal**                | Closes automatically after successful submission.                                                                                                        |
| **Notification / Toast** | Displays: “Submission created successfully.”                                                                                                             |
| **Database / API**       | Creates a record in `Submission` table.                                                                                                                  |
| **Activity Log**         | Logs event “User created a submission for Project {title}.”                                                                                              |
| **Project Owner View**   | Submission appears under the Project’s **Submissions tab**.                                                                                              |
| **Status Logic**         | The submission enters the **New** state. See [Submission Statuses](https://github.com/NEAR-DevHub/nearn/wiki/Submission-Statuses#2-submission-statuses). |

---

## **9. Acceptance Criteria (GIVEN – WHEN – THEN)**

### **Scenario 1: Successful Submission Creation**

* **Given** the Project is active and in “Submission Opens” status
* **And** the Talent is authenticated and authorized
* **When** the Talent enters a valid link, Total Amount, and clicks **Submit**
* **Then** the system creates a new submission and displays: “Submission created successfully.”
* **And** the submission appears in the Project Owner’s dashboard

---

### **Scenario 2: Missing Required Link**

* **Given** the “Link to Your Work” field is empty
* **When** the Talent clicks **Submit**
* **Then** the system prevents submission
* **And** displays: “Add a valid work link to continue.”

---

### **Scenario 3: Invalid Attachment URL**

* **Given** the Talent adds an invalid attachment link
* **When** they click **Submit**
* **Then** the system displays: “One or more attachment links are invalid.”
* **And** the submission is not sent to the API

---

### **Scenario 4: Unauthorized Talent**

* **Given** the user is not assigned to the Project team
* **When** they click **Submit Work**
* **Then** the system displays: “You’re not authorized to submit for this project.”

---

### **Scenario 5: Invalid Total Amount**

* **Given** the Talent enters a non-numeric or zero/negative value in Total Amount
* **When** they click **Submit**
* **Then** the system displays: “Enter a valid compensation amount.”

---

### **Scenario 6: API Failure**

* **Given** all fields are valid
* **When** the API request fails due to a backend error
* **Then** the system displays: “Something went wrong. Please try again.”
* **And** no submission record is created

---
