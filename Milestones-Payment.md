---

# 💰 Feature: Milestones Payment

## 🎨[Design](https://www.figma.com/design/43RN2Z3rawGSh2QVS0e02Q/Nearn?node-id=2452-4737&p=f&t=4S7ooiLzWjGMxscZ-0)

## 🧭 Overview

### **Purpose**

Introduce a structured **split payment (milestone-based)** system for Sponsors managing long-term or staged collaborations within NEARN Listings (Project, Sponsorship).
This feature enables Sponsors to divide the total listing budget into smaller, trackable payments tied to specific deliverables or time periods (weeks, months, or custom milestones).

### **Problem Statement**

Currently, once a Sponsor approves a submission, the only option is to process the full payment immediately.
This creates the following challenges:

* No structured visibility for multi-phase or long-term projects.
* Sponsors manually track completed work and payments, leading to errors or missed transactions.
* Finance teams receive invoices from Talents without clear linkage to Sponsors or project progress.

### **Goal**

To provide an integrated milestone management system that allows Sponsors to:

* Divide project payments into defined milestones.
* Track each milestone’s progress, approval, and payment status.
* Increase financial transparency between Sponsors, Talents, and Finance teams.

---

## 🧩 Scope

### **In Scope**

* Listings: **Project**, and **Sponsorship**.
* Roles involved:

  * **Sponsor** — manages listings, defines milestones, and processes payments.
  * **Talent** — submits work and tracks milestone approvals and payments.
* Payment methods supported:

  * Manual confirmation
  * NEAR Treasury integration
  * Custom payment link

### **Out of Scope**

* Escrow or automated crypto smart contract disbursement.
* Recurring (subscription-style) payments.
* Automatic invoice generation.

---

## 📖 Main User Story

> **As a Sponsor**,
> I want to divide the total payment for a Listing (Project and Sponsorship) into multiple milestones with specific deadlines and amounts,
> so that I can manage payments progressively as the Talent completes stages of work, ensuring better control, transparency, and financial tracking.

---

## 🧱 Supporting User Stories

### **US-1 — Sponsor sets up payment structure**

As a Sponsor, I can choose to pay **in full** or **by milestones** after approving a Talent’s submission and starting the work phase.

### **US-2 — Sponsor defines milestones**

As a Sponsor, I can create one or more milestones with specific:

* Name (optional)
* Amount (required, part of total budget)
* Due date (required)

### **US-3 — Talent tracks milestones**

As a Talent, I can view all milestones (names, due dates, and payment statuses) directly on the listing page once I am selected.

### **US-4 — Talent marks milestone as completed**

As a Talent, I can mark each milestone as **Done** once the deliverable is complete.

### **US-5 — Sponsor reviews and approves milestone**

As a Sponsor, I can review submitted work for a milestone and mark it as **Approved** or **Request Changes**.

### **US-6 — Sponsor completes milestone payment**

As a Sponsor, I can finalize a milestone’s payment using my preferred payment method (Manual, NEAR Treasury, or Payment Link).

### **US-7 — System tracks progress**

As a System, I automatically update milestone statuses as work progresses and notify both Sponsor and Talent of relevant changes (submitted, approved, funded, overdue).

---

## ⚙️ Process Flow

1. **Talent applies** to a Listing.
2. **Sponsor reviews** the Submission and **announces the winner(s)**.
3. Sponsor clicks **Publish and Start Work**.
4. Sponsor opens **Payment Setup** → chooses:

   * Pay **Full Amount**
   * Pay **By Milestones**
5. If **By Milestones**:

   * Sponsor adds milestone details (name, amount, due date).
   * Validation ensures total milestone amount equals total listing budget.
6. **Talent works** on the first milestone.
7. **Talent marks milestone as Done** → status: *Needs Approval*.
8. **Sponsor reviews** milestone → approves or requests revision.
9. Upon approval, Sponsor clicks **Complete Payment**:

   * Selects payment method (Manual / NEAR Treasury / Payment Link).
   * Confirms transaction.
10. Milestone status changes to **Funded**.
11. Repeat until all milestones are funded → listing status auto-updates to **Completed**.

---

## 📊 Data Model (High-Level)

| Entity            | Key Attributes                                                          | Notes                                   |
| ----------------- | ----------------------------------------------------------------------- | --------------------------------------- |
| **Listing**       | `id`, `title`, `budget_total`, `payment_mode` (full/milestone)          | Payment mode defines workflow           |
| **Milestone**     | `id`, `listing_id`, `name`, `amount`, `due_date`, `status`, `funded_at` | One-to-many relation with Listing       |
| **Submission**    | `id`, `talent_id`, `listing_id`, `status`, `milestone_id`               | Used for milestone-level deliverables   |
| **PaymentRecord** | `id`, `milestone_id`, `method`, `amount`, `paid_at`                     | Linked to NEAR Treasury or manual entry |

---

## 🔐 Validation Rules

1. Total milestone amounts **must equal** the total listing budget.
2. No milestone can have a **0** amount.
3. Each milestone must have a **unique due date**.
4. Milestones **cannot be deleted** once work has started (may be marked inactive if needed).
5. Payments can only be processed for **approved milestones**.
6. A milestone can only be funded **once**.
7. If a milestone’s due date passes without completion, system triggers a **reminder notification** to Sponsor and Talent.

---

## 🧮 Status Lifecycle

| Status           | Description                | Transition Trigger         |
| ---------------- | -------------------------- | -------------------------- |
| `Not Started`    | Milestone created          | Listing published          |
| `In Progress`    | Talent working             | Work started               |
| `Needs Approval` | Talent submitted work      | “Mark as Done” clicked     |
| `Approved`       | Sponsor approved milestone | “Approve” clicked          |
| `Funded`         | Payment completed          | “Complete Payment” clicked |

---

## 📫 Notifications

| Event                  | Recipient        | Description                     |
| ---------------------- | ---------------- | ------------------------------- |
| Milestone created      | Talent           | New milestone schedule shared   |
| Milestone due soon     | Sponsor & Talent | Reminder 2 days before due date |
| Milestone marked done  | Sponsor          | Request for review              |
| Milestone approved     | Talent           | Work approved                   |
| Milestone funded       | Talent           | Payment released                |
| Final milestone funded | Both             | Listing marked as completed     |

---

## ✅ Acceptance Criteria (Given / When / Then)

### **AC1 — Payment Mode Selection**

**Given** a Sponsor has approved a Talent submission and started work,
**When** the Sponsor opens Payment Setup,
**Then** they should see two options — *Pay Full* or *Pay by Milestones*.

---

### **AC2 — Milestone Creation Validation**

**Given** a Sponsor chooses *Pay by Milestones*,
**When** they define milestones,
**Then** the system must ensure total milestone sum equals total listing budget and all due dates are unique.

---

### **AC3 — Talent Progress Update**

**Given** a Talent is working on an active milestone,
**When** they complete it and click “Mark as Done”,
**Then** the milestone status changes to *Needs Approval*, visible to both Sponsor and Talent.

---

### **AC4 — Sponsor Review**

**Given** a milestone is in *Needs Approval*,
**When** the Sponsor reviews and approves it,
**Then** the milestone status changes to *Approved*, enabling payment.

---

### **AC5 — Payment Processing**

**Given** a milestone is *Approved*,
**When** the Sponsor clicks “Complete Payment” and confirms via chosen method,
**Then** the milestone status updates to *Funded* and a payment record is stored.

---

### **AC6 — Listing Completion**

**Given** all milestones of a listing are *Funded*,
**When** the last payment is completed,
**Then** the listing automatically transitions to status *Completed*.

---

### **AC7 — Notifications**

**Given** milestones exist with due dates,
**When** any milestone approaches or changes state (Done, Approved, Funded),
**Then** both Sponsor and Talent receive appropriate notifications.

---

## 🧪 Quality & QA Considerations

| Area               | Focus                                                | Expected QA Coverage |
| ------------------ | ---------------------------------------------------- | -------------------- |
| Functional Testing | Milestone setup, validation, progress flow           | Full E2E coverage    |
| Negative Testing   | Budget mismatches, invalid dates, double payments    | Validation           |
| Regression         | Full payment (non-milestone) flow must remain intact | Smoke                |
| Permission Testing | Sponsor vs Talent actions per state                  | Security QA          |
| UI/UX              | Visibility of progress and payment history           | Front-end QA         |
| Integration        | NEAR Treasury or manual payment link handling        | API & backend QA     |

---
