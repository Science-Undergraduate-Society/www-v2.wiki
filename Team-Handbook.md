# www-v2 Team Handbook

This document is the maintainer guide for the UBC Science Undergraduate Society website. It is written for the next team that needs to run, update, and extend this codebase.

## What This Site Is

This repository contains the SUS public website built with Next.js App Router. The codebase is structured around pages, shared components, and data modules that drive most of the site copy and navigation.

The site is not a CMS. Most content is stored directly in `src/data` or in page components, so updates usually require editing code rather than changing a database record.

## Stack

- Next.js 15
- React 19
- TypeScript
- CSS Modules plus a global stylesheet
- `googleapis` for the calendar API route
- `@next/third-parties` for Google Tag Manager
- `lucide-react` and `react-icons` for icons

## Local Setup

Work from the `frontend/` directory.

```bash
npm install
npm run dev
```

Other common commands:

```bash
npm run build
npm run start
npm run lint
```

## Environment Variables

The only runtime variable currently used by the app is:

```bash
GOOGLE_CALENDAR_API_KEY=
```

The calendar API route lives at `src/app/api/calendar/route.ts` and reads that key from `.env.local`.

The file `example.env` also lists `GOOGLE_CLIENT_EMAIL` and `CALENDER_ID`, but the current implementation does not consume them. Keep the example file in sync with the route if calendar auth changes again.

## Application Layout

The app uses the Next.js App Router. The root layout in `src/app/layout.tsx` wraps every page with:

- shared fonts
- Google Tag Manager
- the site navbar
- the site footer

The home page in `src/app/page.tsx` is the public landing page and pulls in the calendar widget plus club information.

## Route Map

### Public Pages

- `/` - home page
- `/about/budget`
- `/about/council-and-procedures`
- `/about/executives`
- `/about/meeting-minutes`
- `/about/portfolios-and-committees`
- `/get-involved/elections`
- `/get-involved/events-and-initiatives`
- `/get-involved/join-sus`
- `/get-involved/sus-clubs`
- `/science-student-centre/event-bookings`
- `/science-student-centre/info`
- `/science-student-centre/room-bookings`
- `/student-services/blue-card`
- `/student-services/drop-in-tutoring`
- `/student-services/external-subsidies`
- `/student-services/grants-and-subsidies`
- `/student-services/sus-pantry`

### API Routes

- `/api/calendar` - fetches upcoming Google Calendar events for the homepage calendar widget

## Shared Components

### Layout

- `src/components/layout/Navbar/Navbar.tsx`
- `src/components/layout/NavbarDesktop/NavbarDesktop.tsx`
- `src/components/layout/NavbarMobile/NavbarMobile.tsx`
- `src/components/layout/Footer/Footer.tsx`

These components define the global site navigation and footer. The desktop and mobile nav variants both read from `src/data/nav.ts`.

### Features

- `src/components/features/Calendar/Calendar.tsx`
- `src/components/features/WorkingGroupMeetingMinutes/WorkingGroupMeetingMinutes.tsx`

The calendar widget calls the API route and parses event descriptions into a structured format. The meeting minutes component renders working-group tabs from a data object.

### UI Library

- `src/components/ui/BannerHeader/BannerHeader.tsx`
- `src/components/ui/BannerSection/BannerSection.tsx`
- `src/components/ui/BlueButton/BlueButton.tsx`
- `src/components/ui/ClubCard.tsx`
- `src/components/ui/CollapsibleBox/CollapsibleBox.tsx`
- `src/components/ui/CollapsiblePanel/CollapsiblePanel.tsx`
- `src/components/ui/CouncilorCard/CouncilorCard.tsx`
- `src/components/ui/FrostedCard/FrostedCard.tsx`
- `src/components/ui/GlassButton/GlassButton.tsx`
- `src/components/ui/ToggleButton.tsx`
- `src/components/ui/Tutors/Tutors.tsx`

These are reusable presentation components. Most have a matching CSS module in the same folder.

## Data Files

The site keeps most content in `src/data`. Treat these files as the source of truth for page content, cards, and navigation:

- `nav.ts` - top navigation structure
- `clubs.ts` - club cards and homepage club links
- `executives.ts` - executive profiles
- `councilors.ts` - council member info
- `committees.ts` - committee descriptions and lists
- `getInvolved.ts` - get-involved content blocks
- `budgetPageLinks.ts` - budget resources and links
- `bluecardPartners.ts` - Blue Card partners
- `eventbooking.ts` - event booking content
- `roombooking.ts` - room booking content
- `grantsAndSubsidies.ts` - funding opportunities shown on SUS pages
- `externalGrants.ts` - external grant listings
- `healthResources.ts` - wellness resources
- `tutors.ts` - tutoring listings
- `volunteerOpportunity.ts` - volunteer opportunities
- `workingGroupMeetingMinutes.ts` - meeting minute links grouped by working group
- `electionCandidates2026.ts` - election candidate profiles
- `locationDict.ts` - room and location names used across the site

If you change the wording or ordering of a page, check whether the content comes from one of these files before editing the page itself.

## Assets

Static assets live under `public/assets`. The important buckets are:

- `logos/` - site and organizational logos
- `navbar-icons/` - navigation icons
- `footer-icons/` - footer and social icons
- `club-images/` - club logos and imagery
- `executive-images/` - executive photos
- `event-images/` - event imagery
- `join-sus/` - joining-related artwork
- `student-science-centre-images/` - SSC visuals
- `pantry-images/` - pantry assets
- `room-images/` - booking room visuals
- `texture/` and `backgrounds/` - decorative backgrounds
- `bluecard-images/` - Blue Card partner assets
- `council/`, `elections-2026/`, `tutor-images/` - page-specific imagery

Many components still use plain `img` tags rather than `next/image`, so keep image sizes reasonable and verify the asset paths carefully.

## Calendar Flow

The homepage calendar works like this:

1. `src/components/features/Calendar/Calendar.tsx` requests `/api/calendar`.
2. The API route uses the Google Calendar API to load upcoming events.
3. The component parses the event title, location, date, and description.
4. The description is expected to include lines like `Demographic:`, `Working Group:`, `Collaborator:`, and `Link:`.

If the calendar content format changes in Google Calendar, update the parser in the calendar component and the event authorship convention together.

## Navigation Notes

The navbar menus are controlled entirely by `src/data/nav.ts`.

If you add or remove a route:

- update the route file under `src/app`
- add or remove the link in `src/data/nav.ts` if it should appear in the main nav
- check the homepage or footer for any hard-coded references to the same destination

## Footer Notes

The footer social links are hard-coded in `src/components/layout/Footer/Footer.tsx`. If the organization adds or removes a social account, update the array there.

## Common Maintenance Tasks

### Add a new page

1. Create a new folder under `src/app`.
2. Add `page.tsx` for the route.
3. Add a CSS module if the page needs local styles.
4. Add the route to `src/data/nav.ts` if it should be in the top navigation.

### Update content on a data-driven page

1. Find the corresponding file in `src/data`.
2. Update the data first.
3. Then check the page or component that renders it.

### Update club or event content

- Clubs are sourced from `src/data/clubs.ts`.
- Homepage calendar content comes from Google Calendar, not a local file.

## Known Implementation Details

- Google Tag Manager is initialized in `src/app/layout.tsx` with the hard-coded ID `GTM-PGBF9S6V`.
- The site uses Figtree for the main typeface and Geist for supporting font variables.
- The codebase mixes server and client components, so check for the `'use client'` directive before moving logic between files.
- Several pages and components rely on CSS Modules next to the component file.

## Verification

Before handing off changes, run:

```bash
npm run lint
npm run build
```

If you change the calendar route, also open the homepage and verify that the event widget loads successfully.

## Where To Start When You Need Context

If you only read three files first, start with:

1. `src/app/layout.tsx`
2. `src/data/nav.ts`
3. `src/components/features/Calendar/Calendar.tsx`

Those three files explain the global shell, site navigation, and the most dynamic homepage widget.
