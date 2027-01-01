# Colours of Hope Studio

*A shared studio by two sisters*

Colours of Hope Studio is a full-stack art portfolio and journal platform designed to give two artists a shared online space for exhibiting artwork, documenting their creative process and connecting with visitors. It combines an editorial browsing experience with account-based community features and a dedicated publishing workflow.

This repository is the public project showcase. The application source, operational configuration and standalone original artwork files are maintained separately and are not distributed here.

## Why this project exists

An art website needs to do more than display images. It should help visitors discover work by medium, understand the stories behind it and engage with the studio without losing the focus on the art itself. For the studio, publishing new work should be manageable without manually maintaining individual web pages.

The project explores how those creative requirements can be translated into a maintainable web application, balancing usability, account security, content ownership and practical deployment constraints.

The longer-term motivation is to turn the sisters’ shared art practice into a way to give back to the community. Phase 2 is intended to explore artwork sales and personalized commissions, with a portion of future proceeds supporting trusted community organizations. Fundraising, sales and donations have not yet been launched.

![Local desktop home page of Colours of Hope Studio, showing its art-led hero and navigation.](screenshots/home.png)

*Local application preview, 1 January 2027.*

## What the application offers

| Area | Phase 1 functionality |
| --- | --- |
| Discovery | Featured artwork, medium browsing, gallery, site-wide search and artwork detail views |
| Journal | Article listings, individual entries and previous/next navigation |
| Community | Public engagement counts; signed-in likes, ratings, comments and saved favourites |
| Accounts | Registration, verification, login, password recovery, profile updates and optional Google sign-in |
| Publishing | Role-restricted artwork and journal publication with image upload |
| Media | Smaller web thumbnails and detail previews; controlled access to originals |
| Design | Art-led editorial layout, warm colours, clear navigation and responsive presentation |

See [Features](FEATURES.md) for the distinction between visitor, member and administrator experiences.

## System at a glance

![High-level system architecture: visitors and studio administrators use the responsive interface and Python application, which manages content, images and relational data.](diagrams/system-architecture.svg)

The web interface uses HTML, CSS and JavaScript. A Python HTTP application handles authentication, publication and engagement operations. JSON stores published catalogue content; relational storage supports accounts and interactions. SQLite supports local operation, with a PostgreSQL configuration prepared for deployment. Pillow creates web image derivatives. Google Identity Services and SMTP support account flows.

See [Architecture](ARCHITECTURE.md) for component boundaries and the planned deployment model.

## Development highlights

- Created an art-led editorial experience with a warm palette, serif headings and clear navigation.
- Designed separate pathways for public browsing, member participation and studio administration.
- Reworked engagement around authenticated accounts and persistent interactions.
- Introduced a media workflow that reduces exposure of original artwork while acknowledging that displayed pixels can still be copied.

The project provides a practical case study in the relationship between design, software engineering and responsible data handling. See the [development journey](DEVELOPMENT_JOURNEY.md).

## Current status

**Phase 1 — local implementation and account verification completed; Render hosting preview pending.** Updated 1 January 2027.

The project owner reports that Google sign-in and SMTP email verification now work locally. The next planned milestone is the hosted preview on Render; there is no public deployment URL yet. Hosted service rechecks, storage and cross-device acceptance belong to that preview and subsequent launch validation, as applicable. No public user-adoption, performance or accessibility-conformance metrics are claimed.

## Documentation

- [Architecture](ARCHITECTURE.md) — application components, data flow and deployment boundaries.
- [Features](FEATURES.md) — functionality and user journeys.
- [Development journey](DEVELOPMENT_JOURNEY.md) — design decisions, trade-offs and learning opportunities.
- [Roadmap](ROADMAP.md) — remaining launch work and possible later enhancements.
- [Changelog](CHANGELOG.md) — public milestone history.

## Application screenshots

The screenshots below show the actual local desktop interface, not mockups or a deployed public website. Engagement counts visible in the captures are illustrative local application state, not audience metrics.

### Gallery and artwork detail

![Gallery with oil pastel and graphite filters.](screenshots/gallery.png)

![Painting detail with artwork preview, description and engagement controls.](screenshots/artwork-painting.png)

### Account experience

![Local login form with email and Google sign-in options.](screenshots/login.png)

See the [complete screenshot gallery](SCREENSHOTS.md) for all 12 captures, including selected work, medium browsing, both artwork details, the journal, About Us, FAQ, footer and registration. A live demonstration link will be added after the Render preview and launch decision.

## Repository scope and rights

This is a documentation-only showcase, not an open-source release of the application. It deliberately excludes executable application code, account records, credentials, deployment secrets, standalone original artwork files and internal audit logs. The owner-supplied interface screenshots depict selected artwork and public-facing studio attribution; they are included solely to document the application. The artists and other respective rights holders retain rights to their artwork, writing, branding and images. No permission to reuse those materials is granted by this repository.
