---

# 🧾 **Software Requirements Document (SRD)**

### Feature: **God Mode (Super Admin Functionality)**

**Version:** 1.0
**Date:** October 17, 2025
**Environment:** Staging (Testing only)

---

## 1. **Purpose**

The purpose of this document is to define requirements for the **God Mode (Super Admin)** feature within the **NEARN platform**.
This role provides extended administrative visibility and control to designated test users (Sponsors) on the **staging environment** only.
Its primary objective is to enable QA, Developers, and Admins to fully inspect, debug, and manage platform data and user dashboards for testing and verification purposes.

---

## 2. **Scope**

**In Scope:**

* Implementation of a **special role ("GOD")** that provides unrestricted access across the platform.
* The **role assignment is manual**, performed directly in the database (`User` table → `role` = `GOD`).
* **Visibility of all system entities** (including deleted or hidden data).
* Ability to **view and manage all Sponsor Dashboards** on staging, regardless of ownership.

**Out of Scope:**

* Any deployment of this role or functionality to **production environment**.
* Any modifications to access control mechanisms beyond staging.
* UI indicators or public visibility of the “God Mode” role.

---

## 3. **Stakeholders**

| Role               | Responsibility                                                        |
| ------------------ | --------------------------------------------------------------------- |
| Product Owner      | Approves requirements and ensures alignment with project goals        |
| Developers         | Implement backend and access-control logic for the God Mode role      |
| QA Engineer        | Validate that all features behave as expected and isolated to staging |
| DevOps             | Ensure role is not deployed or accessible in production               |
| Sponsors (Testing) | Use this mode to test and review multi-user dashboards                |

---

## 4. **Functional Requirements**

### 4.1. **Role Assignment**

| ID   | Requirement                                                                               | Priority |
| ---- | ----------------------------------------------------------------------------------------- | -------- |
| FR-1 | The `GOD` role must be manually assigned in the database in the `User` table.            | High     |
| FR-2 | Only Sponsor-type users may receive the `GOD` role in staging.                            | High     |
| FR-3 | The system must verify and restrict `GOD` role usage to the **staging environment only**. | High     |

---

### 4.2. **Listings and Submissions Visibility**

| ID   | Requirement                                                                                                                                   | Priority |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| FR-4 | A user with the `GOD` role can view/edit/create **all Listings** regardless of status, including those marked as *Deleted*.                                                                    | High     |
| FR-5 | A user with the `GOD` role can view/edit/create **all Submissions**.                                                 | High     |
| FR-6 | Listings/Submissions with “Deleted” status remain visible but must have a clear visual indicator (e.g., a red label or “Deleted” tag). | Medium   |

---

### 4.3. **Sponsor Dashboard Access**

| ID    | Requirement                                                                                                  | Priority |
| ----- | ------------------------------------------------------------------------------------------------------------ | -------- |
| FR-7  | A user with the `GOD` role can access **any Sponsor’s dashboard** on staging.                                | High     |
| FR-8  | A `GOD` user can perform all Sponsor actions (create, edit, publish, delete listings) across all dashboards. | High     |
| FR-9  | `GOD` role access must bypass standard ownership or permission checks.                                       | High     |
| FR-10 | All such privileged actions must be logged for traceability.                                                 | Medium   |

---

### 4.4. **Audit and Logging**

| ID    | Requirement                                                                                            | Priority |
| ----- | ------------------------------------------------------------------------------------------------------ | -------- |
| FR-11 | All actions taken by a `GOD` role must be logged with timestamp, user ID, and affected entity ID.      | Medium   |
| FR-12 | Log records must clearly label actions as “Platform Admin” for GOD role and as "Nearn Admin" for User role to differentiate them from standard user actions. | Medium   |

---

## 5. **Non-Functional Requirements**

| ID    | Requirement                 | Description                                                                                         |
| ----- | --------------------------- | --------------------------------------------------------------------------------------------------- |
| NFR-1 | **Environment Restriction** | Must only be available on the staging domain (`nearn-app-staging.onrender.com`).                    |
| NFR-2 | **Security Isolation**      | Role should never exist or be executable in production codebase.                                    |
| NFR-3 | **Performance**             | The expanded data visibility must not degrade system response time beyond acceptable limits (≤ 3s). |
| NFR-4 | **Maintainability**         | The GOD role should be easily removable from the codebase (feature flag or environment condition).  |

---

## 6. **Acceptance Criteria**

| #    | Condition                                         | Expected Result                                        |
| ---- | ------------------------------------------------- | ------------------------------------------------------ |
| AC-1 | Assign role `GOD` to a Sponsor user in staging DB | The user gains unrestricted access across the platform |
| AC-2 | Visit Listings page                               | User sees all statuses, including deleted              |
| AC-3 | Visit Submissions page                            | User sees all submissions (even deleted or archived)   |
| AC-4 | Open Sponsor Dashboard for another user           | Dashboard fully accessible and editable                |
| AC-5 | Try in production                                 | Role ignored or blocked                                |
| AC-6 | Perform any GOD action                            | Action is logged as “Platform Admin” for GOD User and as "Nearn Admin" for User                         |

---

## 7. **UI/UX Notes**

* No visual UI toggle for entering or leaving “God Mode.”
* However, an **indicator (badge or small label)** in the title of Dashboards dropdown (e.g., “GOD MODE”) is recommended for clarity in staging.
* Deleted listings/submissions should have a distinct **red-out background** or **status tag**.

---

## 8. **Risks and Mitigations**

| Risk                                | Impact   | Mitigation                                   |
| ----------------------------------- | -------- | -------------------------------------------- |
| Accidental deployment to production | Critical | Environment flag hard-coded to staging only  |
| Unauthorized use                    | High     | Manual DB assignment by developer/admin only |
| Data corruption due to full access  | Medium   | Logging and monitoring all GOD actions       |

---

## 9. **Open Questions**

1. Should the GOD role be allowed to modify deleted items (restore, edit, permanently delete)?
2. Should we display a confirmation message before performing destructive actions?
3. Should the GOD role be visually marked in user management tables for debugging?

---

## 10. **Appendix**

**Database Reference:**

```
Table: User  
Column: role  
Allowed values: ['USER', 'GOD']  
```

**Environment Check Example (pseudocode):**

```js
if (process.env.NODE_ENV === 'staging' && user.role === 'GOD') {
  grantFullAccess();
}
```

