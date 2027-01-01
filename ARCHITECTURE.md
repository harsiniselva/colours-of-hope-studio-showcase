# Architecture

[Back to the project overview](README.md)

## Design objective

The application supports an art-first public experience with an authenticated community and a protected studio publishing area. Its architecture is a small integrated web application rather than a distributed microservice platform. This makes the Phase 1 system easier to reason about and operate, while leaving room for later deployment improvements.

## Logical system

![System architecture showing interface, application services, structured catalogue, media storage, relational database and external identity/email services.](diagrams/system-architecture.svg)

| Layer | Technology and responsibility |
| --- | --- |
| Presentation | HTML pages, CSS styling and JavaScript for navigation, search, rendering, interaction and responsive behaviour |
| Application | Python standard-library HTTP server and JSON APIs; coordinates business logic, content and access control |
| Identity | Application-managed accounts and sessions; optional Google Identity Services ID-token verification |
| Published content | JSON-backed artwork and journal catalogues, shared branding and page content |
| Relational persistence | SQLite for local use; optional PostgreSQL backed by a Python database driver for deployment |
| Media processing | Pillow produces compressed, proportionally resized thumbnail and preview derivatives |
| Email | SMTP-backed verification and recovery workflow; local email verification is reported working by the project owner |
| Packaging | Docker configuration using Python 3.12 and a PostgreSQL Compose deployment option |

The application serves pages and APIs together. The browser is not trusted to enforce administrator privileges: the backend is responsible for checking authenticated identity, roles and permitted operations. The diagram is intentionally logical; it does not expose endpoints, network mappings, credentials or internal security implementation.

## Access and interaction

![User access flow showing public browsing, sign-in, authenticated engagement, and role-restricted administration.](diagrams/access-flow.svg)

Visitors may freely browse artwork and journal pages and view engagement counts. To comment, like, rate or save work, visitors are prompted to sign in. The intended browsing context is preserved during the authentication flow; after returning, the requested action is presented again rather than silently submitting it.

Administrators have a separate publishing capability. Backend access checks protect publishing operations and original artwork access. Account and operational records are not part of the public catalogue.

## Content and media lifecycle

![Publishing flow showing an administrator submitting content and images, validation, private originals, web derivatives and published catalogue.](diagrams/publishing-media-flow.svg)

1. An authorized studio administrator submits a content entry and image.
2. The application validates the operation and coordinates storage of the original.
3. Image processing creates a smaller thumbnail for listings and a preview for detail views, preserving aspect ratio.
4. The published catalogue entry is appended so it can be discovered through the site.
5. Visitors receive web derivatives rather than the protected original.

Published catalogue data and uploaded media require durable storage. The database persists account and engagement state separately. The current publishing design targets a single application instance; deploying multiple concurrent writers would require a coordinated storage and publication design.

Web thumbnails have a 480-pixel maximum long edge and previews have a 1,200-pixel maximum long edge, with further relative downscaling where applicable. An optional visible watermark can be configured. These choices reduce unnecessary transfer of large originals; they do not prevent copying of browser-visible pixels.

## Deployment model

The Docker configuration and PostgreSQL option are **prepared**, not a confirmation of hosted production operation. The next planned deployment milestone is a preview on Render. A proposed deployment uses HTTPS termination, a Python application container, PostgreSQL, persistent catalogue/media storage and external SMTP/Google services as enabled.

A real PostgreSQL service (if selected for hosting), durable storage across redeployments, backup/restore and deployed HTTPS behaviour should be checked in the intended deployment environment. Local Google sign-in and SMTP email verification are reported working; both should be rechecked once hosted. A static-only host is not a suitable substitute for the application server because it cannot enforce backend access or protect private originals.

## Engineering trade-offs

| Decision | Reason and limitation |
| --- | --- |
| Lightweight Python backend | Keeps the initial dependency footprint modest; production serving and concurrency must still be assessed. |
| JSON for public catalogue | Straightforward content representation; concurrent publication and recovery need explicit coordination. |
| Relational database for interactions | Supports persistent user-linked state and aggregate engagement; PostgreSQL must be validated independently. |
| Separation of presentation and application logic | Keeps visual styling independent of account, content and engagement operations. |
| Derived public images | Balances image quality with exposure and bandwidth; no web display can guarantee copy prevention. |
| Private source, public documentation | Allows a technical showcase while protecting content and operational details; public readers cannot independently inspect private source. |

Related: [Features](FEATURES.md) · [Roadmap](ROADMAP.md)
