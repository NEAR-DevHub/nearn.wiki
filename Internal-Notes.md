
# 📄 Internal Notes

## 1. Overview

The **Notes** feature allows **Sponsors** to create, manage, and reference short text-based entries attached to entities within the system. Notes improve collaboration, knowledge sharing, and context preservation by enabling quick annotations without modifying the core entity data.

**Supported actions:**

* Create
* View
* Pin
* Copy Link
* Delete

**Visibility:** Notes are visible **only to the Sponsor and members of the Sponsor’s team**. Contributors (talents) **cannot see these notes**.

---

## 2. Objectives

* Provide a lightweight mechanism for **Sponsors** to attach textual context to entities.
* Support collaboration by allowing Sponsor team members to view and interact with Notes.
* Ensure Notes remain **non-intrusive**, contextual, and traceable.
* Enable auditability (who created/deleted a note and when).

---

## 3. Functional Requirements

<details>
<summary><strong>3.1 Create Note</strong></summary>

* Sponsors can create a new note attached to a specific entity.

* Input supports plain text (no formatting).

* Metadata stored:

  * Note ID (UUID)
  * Entity ID (linked object)
  * Author ID
  * Created timestamp

* Notes created are **visible only to the Sponsor and their members**.

</details>

<details>
<summary><strong>3.2 View Notes</strong></summary>

* Notes are displayed in chronological order under the related entity.

* **Pinned notes** remain at the top of the pinned section.

* Each note displays:

  * Author’s name/avatar
  * Creation timestamp
  * Text content

* Notes are **not visible to contributors (talents)**.

</details>

<details>
<summary><strong>3.3 Pin Note</strong></summary>

* A note can be pinned for quick access.
* Multiple notes can be pinned and displayed in the order they were pinned.
* Pinned notes are always shown above unpinned notes.
* Visibility rule: **only Sponsor and their members can see pinned notes**.

</details>

<details>
<summary><strong>3.4 Copy Link to Note</strong></summary>

* Each note has a unique, shareable URL.
* Clicking “Copy Link” copies the direct URL to clipboard.
* Only **authorized Sponsor members** can access the link.

</details>

<details>
<summary><strong>3.5 Delete Note</strong></summary>

* Sponsors can delete their own notes.

* Admins can delete any note.

* Deleted notes should either:

  * Be **hard deleted** (removed completely), or
  * Be **soft deleted** (kept in DB with `deleted_at` timestamp).

* Visibility rule: **deleted notes are removed from all Sponsor member views**.

</details>

---

## 4. User Story

**Title:** Sponsor can manage notes on entities

**As a** Sponsor,
**I want to** create, view, pin, copy, and delete notes attached to entities,
**So that** I can store contextual information, highlight important notes, share them easily, and remove outdated information efficiently.
**Notes should remain visible only to my team and not to contributors (talents).**

---

## 5. Acceptance Criteria (Given-When-Then)

<details>
<summary><strong>AC-1: Create Note</strong></summary>

* **Given** a Sponsor is viewing an entity
* **When** the Sponsor enters text and saves a new note
* **Then** the note is displayed immediately under the entity for Sponsor and their members
* **And** the note shows author and timestamp
* **And** the note is **not visible to contributors (talents)**

</details>

<details>
<summary><strong>AC-2: View Notes</strong></summary>

* **Given** a Sponsor is viewing an entity with existing notes
* **When** the notes are displayed
* **Then** all notes appear in chronological order for Sponsor and their members
* **And** pinned notes are displayed at the top
* **And** each note shows author, timestamp, and content
* **And** contributors (talents) cannot see any notes

</details>

<details>
<summary><strong>AC-3: Pin Note</strong></summary>

* **Given** a Sponsor has multiple notes for an entity
* **When** the Sponsor pins a note
* **Then** that note is displayed at the top of the pinned notes section
* **And** previously pinned notes remain pinned below it in the order they were pinned
* **And** pinned notes are only visible to Sponsor and their members

</details>

<details>
<summary><strong>AC-4: Copy Link to Note</strong></summary>

* **Given** a Sponsor is viewing a note
* **When** the Sponsor clicks “Copy Link”
* **Then** the note’s unique URL is copied to the clipboard
* **And** pasting the URL opens the correct note **only for Sponsor members**

</details>

<details>
<summary><strong>AC-5: Delete Note</strong></summary>

* **Given** a Sponsor is viewing their own note

* **When** the Sponsor deletes the note

* **Then** the note is removed from the UI for all Sponsor members

* **And** if soft delete is enabled, the note is stored with a `deleted_at` timestamp

</details>

---

## 6. Non-Functional Requirements

* **Performance:** Notes loading must not delay entity view (<300ms for 10 notes).
* **Security:** Only authorized Sponsors and their members can access entity-related notes.
* **Auditability:** Track all note actions (create, delete, pin).
* **Usability:** Provide clear error handling (e.g., failed to save note).
* **Visibility:** Notes must **never be visible to contributors (talents)**.

---

