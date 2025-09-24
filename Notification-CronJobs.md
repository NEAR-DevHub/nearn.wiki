---

### 🕐 Notification Delivery Schedule (Cronjobs)

Some notifications are **not sent immediately** after the triggering event. Instead, they are delivered on a **scheduled basis** via backend cronjobs. This means there may be a delay between the event and when the user receives the notification.

| Cron Schedule                  | Notification Type                  | Description                                                    |
| ------------------------------ | ---------------------------------- | -------------------------------------------------------------- |
| **Daily at 12:00 PM**          | `DEADLINE_IN_3_DAYS`               | Sent 3 days before a listing deadline.                         |
| **Daily at 12:00 PM**          | `DEADLINE_EXCEEDED_BY_WEEK`        | Sent 1 week after a deadline has passed.                       |
| **Every 5 minutes**            | `DEADLINE_ENDED`                   | Sent shortly after a deadline ends.                            |
| **Every Thursday at 12:00 PM** | `WEEKLY_ROUNDUP`                   | Weekly summary of relevant updates.                            |
| **Every 5 minutes**            | `TREASURY_PROPOSAL_STATUS_CHANGED` | Status updates for treasury proposals.                         |
| **Daily (not active yet)**     | `NEW_LISTING_FOR_SKILLS`           | Planned: daily digest of new listings relevant to user skills. |

---

### 📌 QA Notes

* These notification types **should not be expected to appear instantly** after the event.
* Delays of up to **5 minutes** (for frequent jobs) or **up to 24 hours** (for daily jobs) are expected.
* If a notification still does not appear **after its expected cron window**, it may indicate a backend delivery issue.
* For `NEW_LISTING_FOR_SKILLS`, the job is **currently inactive**, so notifications will **not be delivered** even if the event occurs.

---
