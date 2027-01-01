# Roadmap

[Back to the project overview](README.md)

Updated 1 January 2027. Phase 1 local development and account verification are complete as reported by the project owner. The immediate remaining milestone is the Render hosting preview; launch acceptance checks below are planned verification activities, not claims that local implementation is incomplete.

## Completed local milestones

- Implemented the Phase 1 portfolio, journal, account, community and publication functionality.
- Configured Google Authentication and SMTP; the owner reports successful local Google sign-in and email verification.
- Captured the current local desktop interface for the [public showcase](SCREENSHOTS.md).

## 1. Next milestone — Render hosted preview

- Deploy the application as a preview using the appropriate hosting configuration.
- Recheck Google sign-in and SMTP verification using the hosted URL; confirm resend and password recovery delivery where not already recorded.
- Exercise public navigation, gallery and journal, authenticated engagement, profile and administrator role boundaries.
- Check desktop, tablet and mobile behaviour and keyboard navigation.
- Validate the selected database, durable catalogue/media storage and backup/restore; if PostgreSQL is selected, exercise its integration.
- Verify HTTPS and deployment access controls without exposing private implementation or secrets.

**Exit criterion:** a recorded hosted preview acceptance result and a list of any issues requiring correction.

## 2. Public launch

- Choose a suitable hosting arrangement with durable storage and minimal practical operating cost.
- Finalize domain/HTTPS and provider configuration.
- Resolve critical preview findings; confirm published artwork rights and appropriate community moderation and privacy policies.
- Add the genuine public site URL to the showcase after launch.

**Exit criterion:** documented launch decision and operational checklist; no unsupported uptime, usage or security guarantees.

## 3. Phase 2 — Art for community support

The long-term aim is to help the community through the sisters’ art practice. Explore artwork sales and personalized commissions, with a portion of future proceeds intended for trusted NGOs or other community-serving organizations. Before implementing this phase, decide the sales workflow, beneficiary-selection process, transparent accounting, payment and privacy requirements. No sales, funds raised, donations or beneficiary outcomes are claimed at present.

Potential additional enhancements include accessibility, artwork/journal organization, moderated community features, measured performance improvements and easier content maintenance.

## Documentation maintenance

Update [Changelog](CHANGELOG.md) and the project status when a meaningful milestone is reached. Keep operational secrets and private implementation outside the public showcase.
