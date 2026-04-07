# Preview Architecture

The preview system lets staff see exactly how a submitted event or initiative will look on the public site before it is approved. It is a two-repo feature: the **internal-update-tool** drives the UI, and **www-v2** owns the rendering page.

The key design decision is that the preview page imports the **same CSS modules** as the live events page rather than duplicating styles. This means any redesign or refactor of the live page is automatically reflected in the preview with no additional work. If the original page goes through redesign or fixes, there is no need to change anything on the internal-tools side. 

---

## Overview

```
internal-update-tool                         www-v2
─────────────────────────────────────────────────────────────────────
PreviewButton (EventPreview.tsx)
  │
  │  buildPreviewUrl() encodes form data
  │  as query params → ?mode=current&title=...
  │
  └──── <iframe src="NEXT_PUBLIC_WWW_URL/preview/events?..."> ──────►  /preview/events/page.tsx
                                                                          │
                                                                          │  reads searchParams
                                                                          │  renders item highlighted
                                                                          │  in the real page layout
                                                                         ◄──── iframe displays result
```

The www-v2 preview page at `/preview/events` reuses the **exact same CSS modules** as the live `/get-involved/events-and-initiatives` page. What staff see in the preview is pixel-identical to what goes live.

---

## internal-update-tool side

**File:** `src/components/EventPreview.tsx`

### `EventPreviewData` interface

```ts
interface EventPreviewData {
  title: string;
  description: string;
  date?: string;       // ISO date string, e.g. "2026-04-15"
  time?: string;       // 24-hour string, e.g. "18:30"
  location?: string;
  link?: string;       // first link URL only
  image?: string;      // first image URL only
  isInitiative?: boolean;
}
```

### `buildPreviewUrl(data, mode)`

Serialises `EventPreviewData` into query params and appends them to `NEXT_PUBLIC_WWW_URL/preview/events`. The `mode` param controls which section the item is highlighted in:

| `mode`       | Highlighted section            | Available for      |
|--------------|--------------------------------|--------------------|
| `"current"`  | Current month events           | Events only        |
| `"upcoming"` | Upcoming events (blue banner)  | Events only        |
| `"initiative"` | Initiatives section          | Events & initiatives |

### Tab behaviour

- For **events** (`isInitiative: false`): shows three tabs — Current Month, Upcoming, As Initiative.
- For **initiatives** (`isInitiative: true`): shows only the Initiative tab.

Each tab re-renders the iframe with a different `mode` param.

### `NEXT_PUBLIC_WWW_URL`

Must be set in `.env.local` on the internal-update-tool side. In local development this is typically `http://localhost:3000` (www-v2 dev server). In production point it at the deployed www-v2 URL.

---

## www-v2 side

### Route

```
frontend/src/app/preview/
├── layout.tsx          ← hides site navbar/footer for iframe display
└── events/
    └── page.tsx        ← renders the preview
```

### `layout.tsx`

Injects a `<style>` tag that sets `header, footer { display: none !important }` so the iframe only shows page content, not the site chrome.

### `page.tsx` — query params accepted

| Param         | Description                              |
|---------------|------------------------------------------|
| `mode`        | `"current"` \| `"upcoming"` \| `"initiative"` |
| `title`       | Event/initiative title                   |
| `description` | Body text                                |
| `date`        | ISO date string (`YYYY-MM-DD`)           |
| `time`        | 24-hour time string (`HH:MM`)            |
| `location`    | Location string (display only)           |
| `link`        | Single link URL                          |
| `image`       | Single image URL                         |

Dates are formatted by `formatDate()` → `"April 15, 2026"`.
Times are formatted by `formatTime()` → `"6:30 PM"`.

### Rendering logic

The page builds one `previewItem: FeaturedEventsInitiative` from the query params. It also constructs three **dummy items** (one for each section) that act as neighbours so staff can see how their item looks in context.

```
mode = "current"    → previewItem in FeaturedEventItem (highlighted)
                      dummyUpcomingEvent in FutureEventItem
                      dummyInitiative in FeaturedEventItem

mode = "upcoming"   → dummyCurrentEvent in FeaturedEventItem
                      previewItem in FutureEventItem (highlighted)
                      dummyInitiative in FeaturedEventItem

mode = "initiative" → dummyCurrentEvent in FeaturedEventItem
                      dummyUpcomingEvent in FutureEventItem
                      previewItem in FeaturedEventItem (highlighted)
```

Highlighted items get a blue outline and a `YOUR ITEM` label badge.

### Components used

| Component          | Mirrors live component in               |
|--------------------|-----------------------------------------|
| `FeaturedEventItem`  | `FeaturedEvents` in `page.tsx` (current month / initiatives) |
| `FutureEventItem`    | `FutureEvents` in `page.tsx` (upcoming section) |

Both components import styles from `../../get-involved/events-and-initiatives/susEvents.module.css` — the same file used by the real page.

---

## `FeaturedEventsInitiative` type

Defined in `src/lib/types.ts`. Both the live page and the preview page use this type.

```ts
export type EventType = "event" | "initiative";

export type FeaturedEventsInitiative = {
    type: EventType;       // "event" or "initiative" — required, used as guard
    isEvent: boolean;
    isFeatured?: boolean;  // pins item to Upcoming Events section
    title: string;
    dates: string;         // pre-formatted display string
    time?: string;
    location?: string;
    description: string;
    pictures: string[];
    links: EventLink[];
}
```

The `type` field is **required**. Firestore documents without a valid `type` field are silently dropped by `isValidEventType()` in `src/lib/events.ts` and will never appear on the live site or in the preview.

---

## Data flow on the live site

The live `/get-involved/events-and-initiatives` page does **not** re-query Firebase on every request. It uses Next.js ISR:

```ts
export const revalidate = 604800; // 7 days
```

The page is statically generated at build time and cached on the CDN. When a reviewer approves a submission in the internal tool, it calls:

```
POST NEXT_PUBLIC_WWW_URL/api/revalidate
x-revalidate-secret: <secret>
```

This triggers on-demand ISR, regenerating only the events page without a full redeploy. The secret must match `REVALIDATE_SECRET` in www-v2's `.env.local`.

**Firebase reads** happen at build/revalidation time only, not on every user page load.

---

## Adding a new preview section

To extend the preview to a new page type (e.g. clubs):

1. Add a new `Mode` value in `EventPreview.tsx` and add a tab entry.
2. Add a new route under `frontend/src/app/preview/<section>/page.tsx`.
3. Build a `previewItem` from searchParams using the same `FeaturedEventsInitiative` shape or a new type as appropriate.
4. Reuse the target page's CSS module so the preview stays in sync with the live layout.
5. Update `NEXT_PUBLIC_WWW_URL` in the internal tool's `.env.local` to point at your local www-v2 dev server.
