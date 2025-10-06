Perfect — here’s your document rewritten in **clean GitHub Wiki Markdown style**, optimized for readability and navigation inside your NEARN Wiki.
It keeps the structure professional and standardized for other NEARN documentation pages.

You can paste it **directly into a new Wiki page** (e.g., `/wiki/Notification-Center`) on GitHub:

---

# 🧭 Feature: Notification Center

## **Overview**

The **Notification Center** allows users to view, filter, and manage all system notifications in one place.
Users can filter notifications by account type (**Talent** or **Sponsor**) and manage them through **Read / Unread** states.

---

## **User Story**

> **As a** registered NEARN user (Talent or Sponsor),
> **I want to** view and manage all my notifications in one centralized panel,
> **so that** I can easily track new activity, mark messages as read, and filter notifications by account type.

---

## **Acceptance Criteria**

### **1. Notification Indicator (Bell Icon)**

**Given** a user is logged into the platform,
**When** a new notification is received,
**Then** the **bell icon** displays a counter showing the number of **unread notifications**.

**And** when all notifications are marked as read,
**Then** the counter should disappear or reset to zero.

---

### **2. Notification Tabs: “Unread” and “Read”**

**Given** the user opens the Notification Center,
**When** the panel is displayed,
**Then** two tabs are visible:

* **Unread** — shows all new or unread notifications.
* **Read** — shows all previously read notifications.

---

### **3. Mark Single Notification as Read**

**Given** the user has one or more notifications in the **Unread** tab,
**When** the user clicks **“Mark as Read”** for a specific notification,
**Then** that notification moves to the **Read** tab,
**And** the unread counter decreases by one.

---

### **4. Mark All as Read**

**Given** there are one or more notifications in the **Unread** tab,
**When** the user clicks the **“Mark all as read”** icon or button,
**Then** all notifications move to the **Read** tab,
**And** the bell icon counter resets to zero.
**And** the "You are all caught up" message displays.

---

### **5. Filter by Account Type**

**Given** the user has access to multiple accounts (e.g., Talent and Sponsor Accounts),
**When** the user clicks the **Accounts dropdown** in the Notification Center,
**Then** the user sees the following filter options:

* Talent Account
* Sponsor Accounts → Each sponsor account listed (e.g., *Sponsor#1*, *Sponsor#2*)

**And When** the user checks or unchecks an account,
**Then** only notifications belonging to the selected accounts are displayed in the list.

---

### **6. Sponsor & Talent Visibility Rules**

**Given** the user is a **Sponsor**,
**Then** they can view notifications for:

* Their **own Sponsor Accounts**
* The **Talent Account** (if available and enabled)

**Given** the user is a **Talent**,
**Then** they can view notifications related only to their **Talent Account**.

---

### **7. Notification Content Display**

**Given** a notification exists (e.g.,
`[Contributor_Name] updated submission in NEARN 29 Sept for #130`),
**When** the Notification Center is opened,
**Then** each notification should display:

* User avatar or icon
* Notification message text
* Project or context reference
* Timestamp (e.g., *“1s ago”*)

---

### **8. UI Consistency & States**

**When** the user interacts with notifications,
**Then** the Notification Center maintains consistent UI behavior:

* Hover highlights a notification item.
* **Read** notifications show **without** a red “dot” indicator.
* **Unread** notifications display a **red dot** indicator.

---

## **Non-Functional Requirements**

* **Performance:** Notifications should load within 2 seconds.
* **Data Integrity:** Read/unread states should persist after page refresh.
* **Access Control:** User permissions (Sponsor/Talent) determine visible notifications.

---

## **Additional Notes**

* The counter updates in real time (via **WebSocket** or **polling**).
* Filters persist within the current session (optional enhancement).
* Notification text may be clickable (optional link to related activity).

---