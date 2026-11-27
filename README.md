# East Zone Sambandh Meet 2026

A public-facing design preview for the East Zone Sambandh Meet 2026 event portal.

## Venue
Sinclairs Retreat Dooars, Chalsa Hill Top, Jalpaiguri, West Bengal – 735206, India.

Official venue source: https://www.sinclairshotels.com/hotels/dooars

## Current status
This repository currently contains a **frontend design preview only**:
- Responsive event landing page
- Venue imagery sourced from the hotel's official website
- Event overview, programme placeholder, gallery preview and app information
- Registration form interaction preview

The registration form does **not** transmit or store submitted data. Do not enter real participant information in this preview.

## Privacy and security boundary
This is a public GitHub repository. Never commit participant names, phone numbers, email addresses, photographs, room allocations, authentication tokens, API keys, passwords, private documents or production database exports.

All participant records and private event content must live in a secured backend/database and private object storage. The public repository may contain only application source, non-secret configuration examples and documentation.

## Planned production architecture
- Web: Next.js / React
- Mobile: Flutter or React Native; alternatively an installable PWA for the first release
- Backend: authenticated API
- Database: PostgreSQL or managed Firebase/Supabase
- Authentication: verified OTP or secure email login
- Storage: private object storage with signed access URLs
- Admin: role-based access, audit log and content publishing workflow
- Notifications: Firebase Cloud Messaging and Apple Push Notification service where supported

No production credentials or live integrations are included in this preview.

## Local preview
Open `index.html` in a modern browser. The venue photographs are currently loaded from the official hotel website and therefore require an internet connection.

## Next approvals / inputs
1. Approve visual direction and homepage layout.
2. Confirm event date(s) and official event contact details.
3. Confirm registration approval workflow and participant categories.
4. Confirm who will be authorised as event administrator.
5. Select backend/hosting account and approve its access/security configuration.
6. Approve the production privacy notice and participant consent wording.

## Image attribution
Venue preview images are served from Sinclairs Hotels & Resorts' official website. Confirm permission/usage terms with the hotel before production reuse or redistribution.
