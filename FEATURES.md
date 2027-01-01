# Features

[Back to the project overview](README.md)

Phase 1 focuses on displaying artwork, telling creative stories, enabling participation and supporting a manageable studio workflow. These capabilities are part of the local application. Hosted availability will follow the Render preview.

## Visitor experience

| Feature | Purpose |
| --- | --- |
| Home | Introduces the studio through selected work, medium-based discovery and recent journal entries. |
| Gallery and detail views | Supports browsing the catalogue and viewing individual artwork information and previews. |
| Search | Finds artwork, journal content and relevant core pages from a shared navigation experience. |
| Journal | Provides article listings, individual entries, author attribution and previous/next article navigation. |
| Engagement overview | Shows likes, ratings, views and comment counts, including zero-count states. |
| About and contact | Introduces the studio, its planned community mission, FAQ, Ask the Artists and general enquiry pathways. |
| Responsive navigation | Provides layouts and collapsible navigation designed for desktop, tablet and mobile use. |

The artwork-specific enquiry form was removed from the Phase 1 detail view; general contact remains available.

## Member experience

- Register, verify an account, sign in or recover a password.
- Use optional Google sign-in when configured.
- Like or unlike artwork and journal content, rate it on a one-to-five scale and maintain saved favourites.
- Read and post dated comments; load more comments in a scrollable thread and remove one's own comments.
- Return to the relevant page and interaction after authentication without silently recording the requested action.
- View and edit current profile information and revisit account-backed saved works.

Likes, ratings and favourites are independent types of account-based engagement. View counts represent an approximate interaction signal, not a measure of unique people or verified reach. Comments require authentication; the internal audit history is not displayed in member profiles.

## Studio administration

- Access restricted publication forms for artwork and journal content.
- Upload images and add structured catalogue entries without editing each public page individually.
- Generate appropriate web imagery for listings and detail pages.
- Access protected original files through authorized application operations.
- Manage relevant content, moderation and account operations under appropriate roles.
- Review internal API activity records for operational purposes.

![Role-restricted publishing and image handling.](diagrams/publishing-media-flow.svg)

The application supports administrator and owner roles. Their authority is enforced on the server, not solely by hiding navigation items. Role restrictions and abuse prevention should be checked in the hosted environment. Internal operational records must remain private.

## Design and presentation

The website uses editorial typography, warm cream and terracotta colours, artwork-led cards, consistent spacing and clear navigation. The [desktop screenshots](SCREENSHOTS.md) show the local interface, including gallery and account experiences. The design supports responsive layouts; hosted cross-device acceptance remains part of the deployment preview.

## Status boundaries

| Capability | Evidence or status |
| --- | --- |
| Phase 1 functionality | Implemented locally |
| Local Google sign-in | Owner reports successful local setup |
| SMTP | Local SMTP email verification completed successfully (project-owner report); recheck after hosting |
| PostgreSQL | Integration configuration supplied; validate if selected for hosted deployment |
| Public production release | Render preview pending; public launch not yet verified |
| Online commerce | Planned Phase 2 exploration: artwork sales/commissions to support community fundraising; not yet launched |

See [Roadmap](ROADMAP.md) for the next milestone and future plans.
