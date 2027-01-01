# Development journey

[Back to the project overview](README.md)

## From a creative brief to an application

The starting idea was a shared studio website for two artists. An editorial portfolio gives each work room to be seen, while the journal provides context for the creative process. The software challenge was to support both the audience and the people maintaining the studio without turning the site into a generic social platform. The sisters also envisage a longer-term community fundraising initiative through future artwork sales and commissions, with a portion of proceeds supporting trusted organizations. This remains a Phase 2 goal rather than an accomplished fundraising outcome.

## Visual design

The interface puts artwork and storytelling first. A warm cream and terracotta palette, serif headings, generous spacing and an art-led homepage create a calm editorial atmosphere. The gallery provides medium-based browsing and detail views, while the journal and account pages share consistent navigation. The [screenshot gallery](SCREENSHOTS.md) records the local desktop interface as of 1 January 2027.

## Decisions that shaped Phase 1

### Discovery before participation

Artwork and stories remain publicly accessible. Interaction features add a reason to return without making account registration a prerequisite for browsing.

### A coherent account journey

Prompting sign-in in the middle of browsing can be disruptive. Preserving a visitor's page and interaction context helps them continue after authentication. The interaction is not submitted automatically, which keeps the user's intent clear.

### Separating presentation from application logic

Keeping the visual presentation distinct from account management, publication and engagement operations makes it easier to refine the interface without changing how data and access are handled.

### Moving engagement into persistent account state

Likes, ratings, favourites and comments are associated with accounts rather than relying solely on local browser state. Public aggregate counts are separate from private interaction histories. The existing view-counter design is explicitly approximate rather than a claim of audience reach.

### Thoughtful artwork handling

The media workflow separates smaller public images from originals available only through authorized operations. This reduces unnecessary exposure while recognizing the limits of any browser-based image protection. Artwork rights and publication consent remain important outside the technical controls.

### Publishing and deployment

Role-gated publishing connects the editing experience to catalogue and media updates. Durable storage, relational persistence, email delivery and backup planning matter because a working local application is not necessarily ready for public hosting. Google sign-in and SMTP email verification are now reported working locally; Render preview is the next active milestone.

## Lessons and trade-offs

This project illustrates how frontend presentation, backend state, authentication, content ownership and operational constraints interact. Local operation and hosted deployment require different considerations, including storage, identity configuration and operational reliability.

The project also illustrates the importance of scope: a focused portfolio and journal can be completed and evaluated before introducing more complex services such as commerce.

## Reflection for academic portfolios

This document describes the project's development and design decisions, not a verified record of any individual's personal work. An applicant using it as supporting material should identify the tasks they actually completed, tools and assistance used, examples they can explain, and lessons they genuinely learned. Describe individual contributions and authorship accurately.

Related: [Architecture](ARCHITECTURE.md) · [Changelog](CHANGELOG.md)
