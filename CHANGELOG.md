# CoreScope – Changelog

## v1.0.2 – 2026-12

A simpler CoreScope: **4 pillars and 12 menu entries** instead of 5 pillars and 22 entries, with no loss of real capability. Every merged tool lives on as a tab, button or mode of the entry that now holds it. Old links (`#dump`, `#scripts`, `#wricef`, `#assist` …) still open the right place.

### Menu
| Pillar | Entries |
|---|---|
| Discover | Program X-ray · Code Scanner · Where-used (fields & structures, variables & parameters, enhancements & exits) |
| Build | Code Check · SQL & Performance · Documentation · Library |
| Operate | Interface Monitor · Batch Jobs · Where's my document? |
| Support | Explain · Version Compare |

### Added
- **S/4HANA readiness** in Code Check (filter and tab): simplification-item rules for MATNR 40, amount field length extension, Business Partner / CVI, MATDOC, ACDOCA, pricing (PRCD_ELEMENTS / KONV), SD status tables (VBUK / VBUP), credit management, output management, SAP HANA sort order and obsolete transactions – each finding names its simplification item and SAP Note.
- **Package mode** in Code Check (replaces the WRICEF inventory): findings per package, top 10 blockers, auto-fix share, effort estimate, unused code per object, the Stream × WRICEF inventory in the details and CSV export.
- **Usage-based scoping** in package mode: objects that never appear in SUSG / SCMON usage data are marked "never called – don't migrate" (live read with column detection, or CSV import).
- **Transport pre-check** in Code Check: enter a request or task; the object list is read from E070 / E07T / E071 through Data Preview and only those objects are checked, with a release gate (Ready to release / Review / Fix first).
- **Change check** in the transport pre-check and Version Compare: only the findings the change introduced (and those it resolved).
- **Fix tiers** on every finding – Deterministic, AI high confidence, Manual – with an effort estimate.
- **Before / after bundle** (ZIP): deterministic rewrites applied, every other finding as a TODO comment. Nothing is changed in SAP.
- **Copy for coding agent**: the findings with tier, line, statement, fix and rewrites as Markdown or JSON for any coding agent working with ABAP through ADT.
- **ATC results** (read only, preview): the latest ATC run of an object through the ADT ATC results feed.
- **SAP's released-API list** (Cloudification Repository) behind the Clean core tab: release state and successors, loaded on request in Settings → Advanced and kept in the browser.
- **Z transaction map** in Program X-ray: transaction → program, screens, called objects and the standard tables it touches, with clean core level and released successors.
- **Static dead-code finder** in the Hotspots tab: FORMs never performed, private methods never called, includes with only unused FORMs, unused local variables.
- **Recent dumps** in Explain: the latest ST22 dumps for your user and custom programs through ADT, explained in one click, with "Show failing line" and "Draft ticket reply".
- **Recent and pinned objects** on the Overview (last 10 per system, browser storage only).
- **Blocked data sources** (Settings → Privacy & guardrails): HR, bank, payment and credential tables are never read by default; editable.
- **Request log** (Settings → Privacy & guardrails): every call CoreScope sent, with time, system, URL and allowed / refused; CSV export; stays in the browser.
- **Role profiles** (Settings): Developer, Support, Architect or Everything.

### Changed
- **Program X-ray** is the hub for an object: one click to Code check, S/4HANA readiness, Clean core, Hotspots, Documentation, Unit test and Batch jobs.
- **Explain** replaces the Dump, Authorization and Activation Error explainers: one paste box that detects what was pasted.
- **Library** replaces Script Library, RAP & CDS patterns, Function library and Functions by stream: one search with category chips, live signature and "Search in system".
- **Ask CoreScope** replaces the Code Assistant page: the last tab of Code Check (Findings · S/4HANA readiness · Clean core · Hotspots · Ask CoreScope), with full-width answers in the same card and table pattern as the other tabs; the AI Plugin stays optional.
- **Code Check** holds Findings, S/4HANA readiness, Clean core and Hotspots as tabs; the Review report is its **Export** button; the ABAP Unit Starter is an action of X-ray and Code Check.
- **SQL & Performance** holds SQL Analyser, Execution Profiler and Runtime & volume as tabs. The SQL console shows counts and timing by default; rows only on request.
- **Where-used** accepts STRUCTURE-FIELD (e.g. `MEPO_TOPLINE-EBELN`) and shows the database tables that store it; Variables & parameters default to "where-used and which value", with the cross-system status in an expandable section.
- **Enhancement Finder** is the third tab of Where-used (Fields & structures · Variables & parameters · Enhancements & exits) – all three answer "where is this used or extended" the same way.
- **Overview**: quick entry with the shared router (it also recognises transport requests and Z transactions), recent and pinned objects, tiles for the 12 entries. The architecture diagram and WRICEF table moved to Settings → About.
- **Popup**: uses the same quick-entry router as the Overview.
- **Settings** order: Systems, AI Plugin, Role profile, Privacy & guardrails, Advanced (team rules, thresholds, released-API data, share with the team), About.
- Manifest: version 1.0.2, description updated, `unlimitedStorage` added (room for the optional released-API list).
- **Name**: "CoreScope – Developer Tools for ABAP and SAP S/4HANA" – the ® after S/4HANA is dropped from the extension and store name and the store summary, and the header and popup tagline now use the same name; the SAP trademark notice stays.

### Removed
- **Table Data Loader** – it generated a Z upload program that writes to tables, which contradicts "Read-Only" and "nothing installed in SAP". Use the S/4HANA Migration Cockpit for data loads. (Available in v1.0.1 if ever needed.)
- **Message Finder** (hidden screen) – unreachable; the Code Scanner preset "Message usage" does the same.
- **Field-to-Table Finder** as a separate hidden screen – folded into Where-used.

### Fixed
- CSV export in Batch Jobs (the export helper did not accept a single row list).
- Unused-code check now also covers global variables, and rewrites apply inside chained declarations (DATA: a, b …).
- Saving a setting before the settings were loaded no longer fails.
- Tab labels with mixed-case words keep their spelling ("qRFC queues", "tRFC calls" instead of "QRFC" / "TRFC").

### Documentation
- New screenshots throughout README and the configuration guide, taken on the built-in sample data (fictitious S4D system). New: overview, S/4HANA readiness, Ask CoreScope, transport pre-check, approval email, Explain and Library; setup shots for role profile, guardrails, email recipients and quality gate.

### Review changes
- **Ask CoreScope is a tab:** the last tab of Code Check, after Hotspots – ask once the scores are reviewed. Answers use the full width – tables across, current and corrected code side by side – instead of a narrow side panel. No typing needed: nine one-click prompts sit in one row (What should I fix first?, Why is this slow?, Fix & correct, Explain, S/4HANA ready?, SQL, Clean core, Security, Unit test) with the AI Plugin switch at the end; the first is answered as soon as the tab opens, and the last answer is kept when you switch tabs. The highlighted header button, the Overview tile and a Program X-ray button open the tab for the object on screen.
- **Where-used** now holds Enhancement Finder as its third tab – 12 menu entries.
- **Operate** order: Interface Monitor · Batch Jobs · Where's my document?

### Explain (review 6)
- **One Explain button** instead of "Explain clipboard" and "Explain": it explains the text in the box, or reads the clipboard when the box is empty. Pasting into the box still explains at once; **Clear** starts over.
- **Visible feedback:** a status line ("Short dump (ST22) explained from the clipboard · 18:20:05"), a short highlight of the result and a scroll to it, also when the same text is explained again. Clear messages when the clipboard is empty or the browser blocks reading it.
- **Type** is detected automatically by default ("Type: detect automatically"); Recent dumps no longer fixes it to "Short dump".

### Ask CoreScope answers (review 5)
- Each of the nine prompts now gives its own answer, opening with a colour-coded one-line verdict (Good · Summary · Attention · Act now):
  - **What should I fix first?** the top 5 ranked by impact and effort, with the reason and the effort for each, then what is left by area.
  - **Why is this slow?** performance only, grouped by root cause with each cause's share of the estimated cost, plus the most expensive blocks.
  - **Fix & correct:** corrected code side by side, ready-to-use rewrites first, **Copy all** (or download) in one go, then what has to be changed by hand.
  - **Explain:** what the code does step by step (purpose, data, calls), the tables it touches and its side effects.
  - **S/4HANA ready?**, **SQL**, **Clean core**, **Security**, **Unit test:** each scoped to its own topic (simplification items, every statement rated plus the weakest one, released successors, authority checks, a test class for the largest unit).

### Email drafts (review 3)
- **Draft ticket reply** in Explain now opens an email draft: To from Settings (editable), subject "Re: Runtime error … in …", the plain-language reply. **Copy** stays. Wording: "Thank you for the report", "analysing".
- **Report failures** in Interface Monitor (all areas), IDocs (the list or one IDoc with its status chain), qRFC queues, tRFC calls, proxy messages, workflow items and Batch Jobs (Attention card or one job with its steps and cancelled runs): a ready email with the failure details and the full list as CSV.
- **Send for rework / Approval email** in Code Check (Findings, Clean core, Hotspots) and the transport pre-check: a colour-coded quality gate (errors, warnings, S/4HANA readiness, clean core score, SQL score, hotspots), why the object was not accepted, what is expected, and the review report attached. Thresholds: Settings → Advanced → Quality gate.
- **How the email is sent:** CoreScope never sends mail and needs no mail account or sign-in. **Open in mail app** fills a new message in the default mail program (a mail link cannot carry files, so attachments are downloaded to attach); **Outlook draft (.eml)** downloads a ready, unsent message *with* the attachments that Outlook and most desktop mail apps open for editing.
- **Settings → Email recipients:** team names, To and Cc addresses and which draft each team is the default for. Stored only in the browser; included in the team settings export.

### Release quality pass
- **Accessibility:** every screen, Settings and the popup pass an automated WCAG check (axe) in light and dark mode – stronger colour contrast for small text, labels for all dropdowns and inputs, keyboard focus on scrollable tables and code, page landmarks and headings.
- **Search:** the tool finder also understands SAP transaction codes and everyday words (ST22, SM37, WE02, SE11, "dump", "authorization" …).
- **Drag & drop:** drop a dump, code or export file onto any text box or file picker.
- **Narrow windows:** filter tabs scroll instead of wrapping.
- **Wording:** consistent capitalisation of tool names, "where-used", "email"; correct singular / plural ("1 entry").
- **AI Plugin:** code blocks in any language are shown as code; the endpoint must use https (localhost excepted); performance answers no longer list S/4HANA data-model items.
- **Security:** the background relay accepts messages only from CoreScope itself and re-checks that a Data Preview call is a single SELECT.
- **Performance:** unused-code check of a 300-object package about 6× faster.

### To verify per landscape
Reading E070 / E071, D020S, SUSG / SCMON through Data Preview, the ADT dumps feed and the ATC results feed with normal developer roles. Each feature explains on screen what to do when your role cannot read it.

## v1.0.1 – 2026-12
- Wildcard search (`Z*SALES*`) in every object field, with "Did you mean".

## v1.0.0 – 2026-12
- Initial release – Google Chrome, non-production DEV / QAS / PRE, five pillars, optional AI Plugin, demo system.
