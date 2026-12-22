# Calendar Operations

Everyone can view events. Owner login is required to create, edit, or delete them. The deployed owner password is the `ADMIN_PASSWORD` Cloudflare secret. Changing it invalidates existing sessions.

| Route | Purpose |
| --- | --- |
| `GET /api/events` | List events |
| `GET /api/session` | Check owner session |
| `POST /api/login` | Sign in |
| `POST /api/logout` | Sign out |
| `POST /api/events` | Create event |
| `PUT /api/events/:id` | Edit event |
| `DELETE /api/events/:id` | Delete event |

Events are kept in the `EVENTS` KV binding under `events`. Event data includes title, date, start/end times, location, notes, repeat mode, and repeat end date. Repeat modes are none, weekly, and biweekly. The Worker limits storage to 1,000 events.

Sources: `calendar.html`, `custom/js/calendar.js`, `src/worker.js`.

## November 2026 Wednesday walks

Julie's November 5 follow-up resolves the November 18 location. The email gives dates and locations. It gives no start or end times.

| Date | Location |
| --- | --- |
| November 4 | Moore Woods |
| November 11 | Grills Preserve, Westerly |
| November 18 | Spellman Park, Stonington |
| November 25 | Roaring Brook Trail, Hopkinton |

All four walks were added and verified on the public calendar on November 8. At that check they were recorded as all-day entries because the email supplied no times. [Julie's schedule email](https://mail.google.com/mail/u/0/#all/1a1ac669db4c8ac8).

The November 19 live-site audit showed all four walks at **11:00 AM**, at the same dates and locations. This supersedes the older all-day display note; the audit did not edit calendar events or establish who updated the times.

See [[Local Development]] and [[Deployment]].

## December 2026 Wednesday walks

The November 29 live event-feed check returned zero December events and zero recurring events. See [[December 2026 Approval]] for the four proposed entries and exact notes. January 2027 is pending.

On November 30, the duplicate check found zero December or recurring events. Added the four approved one-time walks through the owner calendar API and verified that each appears once on the public feed. All start at 11:00 a.m. Eastern with a blank end time and notes that read “weather pending.” December 23 has no walk.

## Event list accessibility

The visual date badge is hidden from assistive technologies. Every event list item also exposes a visually hidden semantic time element with the full occurrence date (including year), so upcoming and month-list dates are announced without duplicating the visual badge.
