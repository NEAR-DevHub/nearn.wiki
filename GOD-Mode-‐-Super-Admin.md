---

# 🧾 **Software Requirements Document (SRD)**

### Feature: **Platform Admin (GOD Mode)**

**Environment:** Staging + Production

---

## 1. **Purpose**

Enable the **Platform Admin (GOD)** role to provide full visibility and management capabilities across Sponsor Dashboards and Listings.

Originally created for staging QA/debugging, it now also supports **operational assistance in production**, allowing Admins to help Sponsors troubleshoot or manage Listings/Submissions when requested.

---

## 2. **Scope**

**In Scope**

* Role `GOD` available in both **staging and production**.
* Platform Admin can:

  * View/manage all Sponsor Dashboards.
  * View/manage Listings and Submissions across the platform.
* All GOD actions must be logged and auditable.

**Out of Scope**

* Public or automated assignment of GOD role.
* Any impersonation or direct login as another user (GOD acts as “Nearn Admin” only).

---

## 3. **Stakeholders**

| Role               | Responsibility                                                 |
| ------------------ | -------------------------------------------------------------- |
| Product Owner      | Approves requirements and alignment with product goals         |
| Developers         | Implement backend access-control and UI behaviors for GOD Mode |
| QA Engineer        | Validate functionality and staging/production enforcement      |
| DevOps             | Ensure GOD Mode production readiness and logging compliance    |
| Sponsors / Clients | Receive support from GOD users when needed                     |

---

## 4. **Functional Requirements**

### 4.1 Role Assignment & Access

| ID   | Requirement                                                                                             | Priority |
| ---- | ------------------------------------------------------------------------------------------------------- | -------- |
| FR-1 | The `GOD` role may be assigned manually **via the database only** in both staging and production.       | High     |
| FR-2 | GOD role grants **Platform Admin** privileges across all Sponsor Dashboards, Listings, and Submissions. | High     |
| FR-3 | Access control must ensure GOD actions are fully **logged and auditable** in both environments.         | High     |
| FR-4 | Only authorized core team members may hold the GOD role.                                                | High     |

### 4.2 Listings Visibility & Management

| ID   | Requirement                                                                                   | Priority |
| ---- | --------------------------------------------------------------------------------------------- | -------- |
| FR-5 | A `GOD` user can view and manage **all Listings**, regardless of status or ownership.         | High     |
| FR-6 | Listings with a “Deleted” status remain visible to GOD users.                                 | High     |
| FR-7 | Deleted listings must have a prominent visual indicator (e.g., a “Deleted” tag or red label). | Medium   |

### 4.3 Sponsor Dashboard Access

| ID    | Requirement                                                                                                | Priority |
| ----- | ---------------------------------------------------------------------------------------------------------- | -------- |
| FR-8  | A `GOD` user can open **any Sponsor Dashboard** in staging or production.                                  | High     |
| FR-9  | A `GOD` user can perform Sponsor-level actions (create, edit, publish, delete Listings) across dashboards. | High     |
| FR-10 | `GOD` access bypasses standard ownership and permission checks.                                            | High     |
| FR-11 | All privileged actions must be logged for traceability.                                                    | Medium   |

### 4.4 Audit and Logging (labels & visibility)

| ID    | Requirement                                                                                                                                                                                                                                                                                                                                                                       | Priority |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-12 | **Log & UI labeling behavior:** <br> • **Logs:** Actions by a `GOD` user must be recorded and labeled as **“Platform Admin”**. <br> • **Sponsor-facing UI:** Sponsors cannot see the GOD user identity; actions appear as **“Nearn Admin”** with Nearn avatar. <br> • **Admin-facing UI / Logs:** GOD users and Admins see the real user identity in audit tools and server logs. | Medium   |

---

## 5. **Non-Functional Requirements**

| ID    | Requirement              | Description                                                                              |
| ----- | ------------------------ | ---------------------------------------------------------------------------------------- |
| NFR-1 | Environment Availability | GOD Mode is available in **staging and production**.                                     |
| NFR-2 | Production Safeguards    | All GOD actions in production must be automatically logged with timestamps and user IDs. |
| NFR-3 | Access Governance        | Role assignment restricted to verified admin accounts; no UI self-assignment.            |
| NFR-4 | Accountability           | Each GOD action traceable to a specific admin user ID in logs.                           |
| NFR-5 | Transparency             | Sponsor UI shows “Nearn Admin” for GOD actions; no internal user identity is revealed.   |
| NFR-6 | Performance              | Additional visibility must not increase page load time beyond acceptable limits (≤ 3s).  |

---

## 6. **Acceptance Criteria**

| #    | Condition                                  | Expected Result                                                                                       |
| ---- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| AC-1 | GOD role assigned in staging or production | User receives Platform Admin access                                                                   |
| AC-2 | GOD opens Sponsor Dashboard                | Can manage all Listings/Submissions as “Nearn Admin”                                                  |
| AC-3 | GOD performs any action                    | Server logs record the action labeled **“Platform Admin”**; Sponsor-facing UI shows **“Nearn Admin”** |
| AC-4 | GOD action reviewed in admin audit         | Shows real GOD user identity                                                                          |
| AC-5 | Unauthorized user attempts to set GOD role | Rejected and logged as access violation                                                               |

---

## 7. **UI / UX Notes**

* GOD Mode is enabled via **database role assignment** — no UI toggle.
* Dashboard dropdowns display **GOD MODE** label/title per entry for context.
* Deleted Listings have a red “Deleted” tag or distinct style.
* Sponsor-facing views hide GOD user identity; actor appears as **“Nearn Admin”** with custom avatar.
* Admin-facing logs show the real GOD user identity and label actions as **“Platform Admin”**.

---

## 8. **Risks & Mitigations**

| Risk                            | Impact   | Mitigation                                                         |
| ------------------------------- | -------- | ------------------------------------------------------------------ |
| Accidental misuse in production | Critical | Restrict role assignment to verified admins; audit logs mandatory. |
| Unauthorized assignment         | High     | Manual DB assignment only; access control enforced.                |
| Data integrity errors           | Medium   | Log all actions; enable monitoring and rollback procedures.        |

---

## 9. **Appendix**

**Database Reference**

```
Table: User  
Column: role  
Allowed values: ['USER', 'GOD']
```
