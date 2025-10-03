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
| **Daily at 3:00 PM UTC-0**     | `NEW_LISTING_FOR_SKILLS`           | Sends a daily digest of new listings matching user skills. Picks a random listing created in the last 7 days that hasn’t been emailed yet. Only listings with variable compensation or ≥ 1000 USD are eligible. Currently active on staging for manual testing via a webhook. |

---

### 📌 QA Notes

* These notification types **should not be expected to appear instantly** after the event.
* Delays of up to **5 minutes** (for frequent jobs) or **up to 24 hours** (for daily jobs) are expected.
* If a notification still does not appear **after its expected cron window**, it may indicate a backend delivery issue.
* For NEW_LISTING_FOR_SKILLS:
> The job runs daily at 3 PM UTC in production.

> Sends to users whose skills match a listing.

> Only listings created in the last 7 days and not previously emailed are selected.

> Only listings with variable compensation or ≥ 1000 USD are eligible.

> On staging, it can be manually triggered via webhook for testing. Endpoint will be removed after testing.

---
