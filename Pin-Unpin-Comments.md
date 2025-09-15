# 📌 Pinned Comments – Requirements

## 1. Overview

The **Pinned Comments** feature allows Sponsors to highlight important messages within a contributor’s submission details.
This ensures that critical information remains visible and accessible, improving collaboration and reducing the chance of missing updates.

The feature applies across **all listing types**:

* Bounty
* Project
* Sponsorship

---

## 2. Background

* Bounties, projects, and sponsorships often generate a large volume of comments.
* Useful or actionable messages are frequently buried in the thread.
* Sponsors need a way to **elevate important comments** for the contributor.

**Goal:** Enable sponsors to pin comments in a submission so that they remain visible at the top, only for the relevant contributor and sponsor(s).

---

## 3. User Story

> As a **Sponsor**,
> I want to **pin important comments in a contributor’s submission**,
> so that **the contributor can easily see and act on the most relevant information**.

---

## 4. Acceptance Criteria

### 4.1 Pinning

* Sponsors can click **“three dots” (options menu)** on any comment.
* The menu provides an option: **“Pin Comment”**.

### 4.2 Pinned Comment Display

* Pinned comments appear in a dedicated **“Pinned Comments” block** at the top of the submission details.
* Pinned comments are visible to:

  * The **sponsor(s)** of the listing.
  * The **contributor** who owns the submission.
* Other contributors **cannot see pinned comments** on submissions that are not theirs.

### 4.3 Multiple Pins

* If multiple comments are pinned:

  * Display them in **ascending order of creation date** (oldest first).

### 4.4 Unpinning

* Sponsors can unpin by selecting **“Unpin Comment”** from the options menu.
* Once unpinned, the comment returns to its normal chronological position.

### 4.5 Permissions

* **Only sponsors** can pin/unpin comments.
* Contributors can only **view** pinned comments in their own submission.
* Admins (if applicable) may override pin/unpin.

---

## 5. Scope of Listings

The feature must be supported consistently across:

* **Bounties**
* **Projects**
* **Sponsorships**

---

## 6. Visibility Rules

* Pinned comments are **submission-specific** (not global across the listing).
* Contributors see pinned comments **only in their own submission detail view**.
* Pinned comments are **persistent** across sessions until unpinned.

---

## 7. Open Questions

* Should there be a **maximum number of pinned comments per submission** (e.g., 3–5)?
* Should pinning trigger a **notification** to the contributor?
* If multiple sponsors are attached to a listing, can **all sponsors** pin/unpin, or only the bounty/project owner?
* Should we allow **manual reordering** of pinned comments in future versions?

---

## 8. Risks & Considerations

* **Clutter risk:** Too many pinned comments could overwhelm the top block.
* **UI clarity:** Pinned comments must be visually distinct (highlight, badge “Pinned by Sponsor”).
* **Permissions enforcement:** Strong role-based checks to prevent other contributors from seeing unrelated pins.

---

## 9. Future Enhancements (Post-MVP)

* **Pin limits** (configurable).
* **Contributor notifications** when their comment is pinned.
* **Manual ordering** of pinned comments by sponsors.
* **Analytics** (e.g., “X users viewed this pinned comment”).

---
