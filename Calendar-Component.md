# Calendar Component

The `SusCalendar` component renders an interactive monthly calendar on the Events & Initiatives page and the homepage. It fetches events from the SUS Google Calendar via a Next.js API route using a service account.

---

## Architecture

```
Google Calendar (SUS calendar)
        ↓  service account auth
/api/calendar  (route.ts)
  - Authenticates with GOOGLE_CLIENT_EMAIL + GOOGLE_PRIVATE_KEY
  - Fetches up to 20 upcoming events via googleapis v3
  - Returns raw CalendarApiItem[] as JSON
        ↓
SusCalendar component (Calendar.tsx)
  - fetch('/api/calendar') on mount
  - parseEvents() transforms raw items → Event[]
  - Renders 6×7 month grid
  - Popup (React portal) on hover/click
```

---

## Files

| File | Purpose |
|------|---------|
| `src/app/api/calendar/route.ts` | Server-side API route — authenticates and fetches from Google Calendar |
| `src/components/features/Calendar/Calendar.tsx` | Client component — renders the grid and popups |
| `src/lib/types.ts` | `Event` and `EventDescription` types |

---

## Google Cloud Console — susubc-webpage project

All credentials live in GCP project **susubc-webpage**.

Go to **APIs & Services → Credentials** to find:

### API Key
| Name | Restrictions |
|------|-------------|
| `google calendar` | Google Calendar API only |

This key is stored as `GOOGLE_CALENDAR_API_KEY` in `.env.local`. It is currently unused in the route (service account auth is used instead) but kept as a fallback reference.

### Service Account
| Email | Purpose |
|-------|---------|
| `reader@susubc-webpage.iam.gserviceaccount.com` | Read-only access to the SUS Google Calendar |

The service account must be added as a viewer on the SUS Google Calendar (Calendar Settings → Share with specific people → add the service account email with "See all event details" permission).

To get or rotate the private key:
1. **IAM & Admin → Service Accounts** → click `reader@susubc-webpage.iam.gserviceaccount.com`
2. **Keys** tab → **Add Key → Create new key → JSON**
3. Open the downloaded file, copy `private_key` and `client_email`
4. Update `.env.local` (see Environment Variables below)

---

## Environment Variables

```
GOOGLE_CLIENT_EMAIL=reader@susubc-webpage.iam.gserviceaccount.com
GOOGLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
CALENDER_ID=c_d4a570600fdaa112f1ac7be82285135369cdeb870a16b32a4b68df61fdad7dd5@group.calendar.google.com
GOOGLE_CALENDAR_API_KEY=<key from GCP Credentials page>
```

**`GOOGLE_PRIVATE_KEY` formatting:** The private key in the JSON file uses literal `\n` characters. When pasting into `.env.local`, wrap the entire value in double quotes and keep the `\n` as-is — the route calls `.replace(/\\n/g, '\n')` to convert them to real newlines at runtime.

**`CALENDER_ID`:** The SUS Google Calendar ID. This can be found in Google Calendar under **Settings → [Calendar name] → Integrate calendar → Calendar ID**. The public Google Calendar link on the events page encodes the same ID in its `cid` query param (base64).

---

## How `route.ts` works

```ts
const auth = new google.auth.GoogleAuth({
  credentials: {
    client_email: process.env.GOOGLE_CLIENT_EMAIL,
    private_key: process.env.GOOGLE_PRIVATE_KEY?.replace(/\\n/g, '\n'),
  },
  scopes: ['https://www.googleapis.com/auth/calendar.readonly'],
});

const events = await calendar.events.list({
  calendarId,
  timeMin: new Date().toISOString(),  // future events only
  maxResults: 20,
  singleEvents: true,                 // expands recurring events
  orderBy: 'startTime',
});
```

Returns `events.data.items` — a raw array of Google Calendar event objects.

---

## Event parsing — `parseEvents()`

The component transforms raw API items into the `Event` type:

**Title and time** are both extracted from the `summary` field. The convention is:
```
Event Name (6:00 PM)
```
- Title → everything outside the parentheses: `"Event Name"`
- Time → content inside parentheses: `"6:00 PM"`
- If no parentheses → time is `"All day event"`

**Description** is parsed as `key: value` lines:

| Key in description | Maps to |
|--------------------|---------|
| `demographic` | Who the event is for |
| `working group` | Associated SUS working group |
| `collaborator` / `collaborators` | Collaborating teams |
| `link` / `links` | Event registration or info URL |

Any unrecognised lines are ignored. Missing keys fall back to defaults (`"Any student"`, `"N/A"`, `"None"`).

**Example Google Calendar event description:**
```
demographic: All science students
working group: Events
collaborators: FYC
link: https://example.com/rsvp
```

---

## Calendar grid

`getMonthMatrix()` always produces a 42-cell (6×7) grid. The grid starts on the Monday of the week containing the 1st of the displayed month. Days outside the current month are rendered with a dimmed style (`cellOutside`).

---

## Popup

Event details are shown in an `EventCard` rendered via `createPortal` into `document.body`. This lets it escape any `overflow: hidden` parent. Position is calculated from `getBoundingClientRect()` of the clicked element, with viewport boundary checks. On mobile (< 600px) it centers instead of anchoring to the element.

Two open modes:
- `hover` — closes when the mouse leaves the popup
- `click` — stays open until clicking outside

---

## Adding events to the calendar

Events appear in the calendar by adding them directly in **Google Calendar** to the SUS calendar. The service account only has read access — it cannot create events.

Make sure to:
1. Add the event to the correct SUS calendar (not a personal calendar)
2. Follow the `summary` convention `Event Name (time)` if you want the time displayed
3. Add structured `key: value` lines in the description for demographic/working group/link metadata
