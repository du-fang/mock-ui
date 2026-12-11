# Outreach mock UI

[Open the hosted prototype](https://du-fang.github.io/mock-ui/)

Open any HTML file directly in a modern browser. Each file contains the complete current mock UI, its stateful mock, schema, operation documentation, examples, styles and icons. No server, network access or companion file is required.

Use **API activity** to open the inspector. **Live calls** shows triggering actions, pending calls, variables and full responses. **Screen contract** lists when/why each operation runs, input types, response types, UI mappings, validation and permissions. **Try states** reloads the screen with slow, empty or failing responses, and offers invalid-input and denied-permission examples. **Screens** opens any other screen within the same file.

Use the ordinary UI controls to work through calls, outcomes, inbox replies, campaign setup, content, bulk texts, supervision and reports. Provider controls simulate voice, SMS and Giving callbacks locally. View as switches between Alice/Ben (callers) and Dana (supervisor). Refresh activities moves unreserved callbacks forward and incoming texts to recent timestamps.

Each file starts a fresh independent dataset; changes last until reload. The clock advances from 19:00 UTC on the current or next weekday so calling-hour workflows remain usable. It is explicitly shown in the inspector. Normal native form validation, leases, versions, work ownership and mock business rules remain active.

The current contract has no GraphQL subscriptions. The UI uses queries on navigation, explicit refresh and polling; polling reasons are shown in the inspector. External identity, telephony, payments and messaging are simulated. No real calls, payments, emails or messages are sent.

## Publishing updates

GitHub Pages serves the root of `main`. The empty `.nojekyll` file publishes the HTML directly. Replace the exported HTML files and `manifest.json`, then commit and push to `main` to update the site. No installation or build step is required here.

These files are exported from `RNL-Engage/docs/outreach-design/interactive-prototype`. Regenerate them in the source project with `node standalone/build.cjs` from `ui-prototype`, then copy the exports here. `manifest.json` records the source and HTML hashes for the reviewed bundle.

## Screens

- [Overview](overview.html) — Start or resume work and review waiting conversations and callbacks.
- [Team overview](team-overview.html) — Review campaign progress and follow links to work needing attention.
- [Campaigns](campaigns.html) — Find, create, copy and open campaigns.
- [Campaign summary](campaign-summary.html) — Review the campaign and move through its six setup steps.
- [Campaign details](campaign-details.html) — Edit campaign name, purposes, dates and lifecycle.
- [Campaign audience](campaign-audience.html) — Choose segments or a list, preview, and import the audience.
- [Campaign pools](campaign-pools.html) — Edit criteria, preview selection and apply placement.
- [Campaign activities](campaign-activities.html) — Configure scripts, questions, result codes, hours and follow-ups.
- [Campaign callers](campaign-callers.html) — Assign callers and set their pool order.
- [Review and activate](campaign-readiness.html) — Resolve readiness issues and activate a campaign.
- [Caller: start work](caller-start.html) — Choose a shift and start a calling session.
- [Caller: preview](caller-preview.html) — Review the next constituent, choose a phone, skip or call.
- [Caller: active call](caller-live.html) — Use script, text, gift, callback, profile and supervisor tasks.
- [Caller: wrap-up](caller-wrap-up.html) — Record results, answer required questions, save and finish.
- [Text inbox](inbox.html) — Read and reply, manage drafts, recover failed sends and close conversations.
- [Audience and history](audience.html) — Find constituents, review history and manage contact restrictions.
- [Bulk texts](bulk-texts.html) — Review, launch, schedule, pause and inspect a bulk run.
- [Scripts and templates](templates.html) — Edit and publish revisions, preview merge fields and add pictures.
- [Supervision: live](supervision.html) — Monitor work, support callers and resolve outstanding work.
- [Supervision: review](review.html) — Inspect, correct and approve saved outcomes.
- [Supervision: callbacks](callbacks.html) — Filter, reassign, release and reschedule callbacks.
- [Supervision: pools](assignments.html) — Manage caller assignments and pool order during a shift.
- [Shifts](shifts.html) — Create shifts, correct hours and complete closeout.
- [Results](results.html) — Filter results, compare breakdowns and open matching records.
- [Review coverage](coverage.html) — Review implemented use cases and the remaining integration boundaries.
