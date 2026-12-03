# Dashboard and authenticated Home

## Existing DashboardAtletico repository

`DashboardAtletico` is a separate, static single-page PWA published through GitHub Pages for public consultation. Its README identifies fans, athletes, and members as audiences. A service worker caches the page and public results data for offline use.

The season dashboard already covers:

- Multiple basketball and football teams, including youth competitions, with fixtures, scores, team summaries, and group standings.
- Filters by sport, team, and free text, plus a match center, recent results, source links, and local weather.
- A monthly association calendar that displays sports fixtures alongside community events and team duty turns (“Stacce”).
- A next-assembly panel with date, location, and agenda.

The embedded sports data separates teams from fixtures. A fixture records its team, competition/category, date, time, home and away sides, venue, round/leg, score, source, and notes. Volleyball is currently represented by a team placeholder waiting for its official calendar.

The association calendar uses a separate embedded structure for events and Stacce turns. It is combined with sports fixtures for display, but it is not a shared activity store. The assembly panel reads an event of kind `assemblea`; it does not manage assembly membership, attendance, minutes, or decisions.

The dashboard can add, edit, and delete fixtures and edit standings. These changes are saved in the current browser's `localStorage`, not shared between users. JSON and CSV import/export provide local backup and transfer. They do not provide concurrent, centrally managed records.

The `aggiorna-risultati.mjs` script retrieves competition results from federation and league sources, matches them to scheduled fixtures, and writes `risultati.json`. The workflow runs on a schedule and can publish the static dashboard. This is result collection, not management of individual federation registrations.

The repository does not provide member records or cards, payment records, individual rosters and team roles, application accounts, permissions, call-ups, attendance, or training plans and exercise libraries.

## Relationship between the two systems

The repositories cover different parts of the product:

- `atletico-hub` has authentication, an API, PostgreSQL, and a player roster, but its Eventi and Convocazioni pages are placeholders.
- `DashboardAtletico` has a public multi-sport results experience and a calendar display, but its interactive changes are local to each browser.

The overlap includes calendar and competition data, and extends to the sports overview shown after sign-in. The important gap is not another public schedule view; it is shared operational data and workflows for members, teams, training, participation, and association administration.

The current `DashboardAtletico` repository publishes a public PWA. In the target, its sports dashboard becomes the authenticated Home in Atletico Hub, replacing the public surface. Hub is the authoritative source for fixture schedules, manually corrected scores, and result provenance.

## Authenticated Home overview

The current `home-overview` specification defines three Home panels: next events, call-ups, and notifications. The current React `HomePage` renders marked sample rows and makes no API call.

`DashboardAtletico` already implements a substantial sports overview that could inform the signed-in Home: upcoming matches, recent results, counts for teams and fixtures, results entered, games in the next seven days, team performance, and standings. Its public multi-sport data is a stronger basis for the sports summary than the current sample rows.

The current public dashboard is not itself a complete authenticated Home:

- It has no signed-in identity or permission context to tailor information to a person or team.
- It has no match call-ups, attendance, or user notifications.
- Its sports summary and the three panels in the `home-overview` specification are related but not identical concepts.

The target signed-in Home carries over the full consultation experience described in [Existing DashboardAtletico repository](#existing-dashboardatletico-repository). It combines the shared sports summary with call-ups, attendance, and personal information scoped to the user's account or team. Changes to schedules, results, standings, and call-ups belong in authorized association or team management areas, not in the Home. Further user-specific personalization will be defined as the product evolves.

## Sources

- The `DashboardAtletico` repository: its README, season dashboard, results updater, results data, PWA files, and GitHub Actions workflow.
- The [home-overview specification](../../../../openspec/specs/home-overview/spec.md) and current React Home page and sample content.
- [Current architecture](../../../../ARCHITECTURE.md).
- [ADR-0009: DDD and Clean Architecture across backend modules](../../architecture/adr/0009-use-ddd-and-clean-architecture-across-backend-modules.md).
