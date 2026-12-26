# CoreScope – Changelog

## v1.0.4 – 2026-12

Built on 1.0.3 from customer feedback. Same 12 menu entries, still read-only, no new browser permissions, no scoring change.

**New**
- **Dynamic calls** (X-ray, Documentation, release risk): calls whose target is a variable are listed with their line and the values the code assigns. The where-used list does not show them. `SUBMIT lv_prog` is no longer listed as a program named LV_PROG.
- **Cutover list** (Code Check → Transport): paste several requests, up to 50, and get one table, worst first. Each verdict is the one from the request's own pre-check; click a request to open it. The number of requests and objects is shown before anything is read. Stop / Resume and CSV.
- **Check code from files** (Code Check and Inventory): choose or drop source files or an abapGit ZIP. Same rules and scores as from the system, no SAP read. Parts that need a system are switched off and say so.
- **OData and $batch errors** (Explain): paste the response from the browser. The failed requests come first, each with cause, fix and the place to look.
- **Community link** beside each SAP Note link: searches SAP Community for the same note number. Marked as community content, not official SAP guidance.

**Fixed**
- **SEGW project scan**: finds all four classes (DPC, DPC_EXT, MPC, MPC_EXT) when the project name ends in _SRV, when many classes match and when classes were renamed. A class that is really missing is reported with the names that were searched. The Beta label is gone.
- An include that two checks need at the same moment is read from SAP only once.
- The subject of a rework email names security findings as such. It called them readiness findings before.

**Clearer**
- **SQL score**: Code Check now says that its score is rated from the code alone, and that SQL & Performance also reads table keys and indexes, so its score can be lower. Both scores are unchanged.
- **Code Check and Transport**: slimmer header, one-line tiles and folded details, so findings start higher on a 14-inch laptop. In Transport the tiles jump to their findings.
- **Softer dark mode** and a calmer header, more compact cards on small screens, menu labels no longer cut off.
- **"Assisted fix"** replaces the label "AI · high conf.". These findings come from rules; the label describes the kind of fix. The tiers and the numbers are the same.
- **One-line banner on every tool** from the first visit; "What is this?" opens the text. The whole menu now fits on a 1366 × 768 screen.
- The "Changed in 1.0.3" notice appears only after an update from a version before 1.0.3.
- Correct singular and plural everywhere ("1 error", "20 findings").

## v1.0.3 – 2026-12

Fixes for the five known 1.0.2 issues, the SQL score fix, Inventory in Code Check and a calmer, cleaner look. Same 12 menu entries, still read-only.

### Final release – review follow-ups (agreed in the 1.0.3 review and gap analysis)
Read-only as before, no new browser permissions, still 12 menu entries.

**Open in SAP, simpler and in one tab**
- **Open in SAP opens the object itself** (SE38 / SE24 / SE37 display) and **copies the line** to the clipboard: in SAP press Ctrl+F, paste, Enter. Code Search (CODE_SCANNER) is no longer used, so there is no package lookup and no empty hit list. A saved "Code Search" setting is read as "open the object".
- **One SAP tab**: every link into SAP (Open in SAP, monitors, X-ray, tables) reuses the same browser tab instead of opening a new one each time. Ctrl / middle click still opens a new tab.
- **Tables and function modules on the line**: Show line offers up to 3 buttons such as "BKPF ↗" that open the table in SE11 or the function module in SE37; double-click a selected name in the source does the same. X-ray lists SE11 and SE16N for tables read and SE37 for function modules.
- **Eclipse ADT** stays in Other ways, marked "not yet validated".

**Security and privacy**
- **Security rules X04–X10** in Code Check (category Security): possible SQL injection in a dynamic WHERE (X04, error), function module that changes data without AUTHORITY-CHECK (X05), OPEN DATASET with a variable path and no file name check (X06), hard-coded SY-UNAME check (X07), CALL TRANSACTION without authority check (X08), GENERATE SUBROUTINE POOL / INSERT REPORT (X09, error), CLIENT SPECIFIED / USING CLIENT (X10).
- **Security verdict in the quality gate**: a 7th gate row, "Security findings (errors and warnings)", default at most 0 (Settings → Quality gate). Scoring change, approved: objects with a security warning now get "Needs rework".
- **Privacy check before anything leaves the browser** (Ask CoreScope / AI, email drafts, coding-agent handoff): passwords and secrets in literals, API keys and tokens, IBANs (checked), email addresses and personnel numbers. A dialog appears only when something is found: Mask and continue, Continue as is, or Cancel.

**Clean core and inventory**
- **CDS check** in Inventory, as a separate group (ABAP counts and scores do not change): CDS views and behavior definitions get a clean core level and findings – old DEFINE VIEW with sqlViewName, access control off or missing, SAP tables read directly, unreleased SAP views, behavior definitions without strict mode or authorization master. CDS CSV.
- **SEGW project scan (Beta)**: enter an OData V2 project; its DPC / MPC classes are checked, each with its own scores, plus two Gateway checks ($filter not pushed down, $count that reads all rows). Beta: classes are found by SEGW's naming rule.
- **Suggested keep / retire** column when usage data is loaded, with "Accept suggested keep / retire" (your own tags are never changed).
- **Executive PDF**: a one-page inventory summary for managers (print or save as PDF).
- **Released APIs card** collapses to a one-line summary after the first view.

**Before you release (Transport mode)**
- **Overwrite and overtake warning**: the same objects in other open requests, or in requests released after this one (E070 / E071, read in chunks through the load guard).
- **Risk rank H / M / L** per object with the reasons that set it, and a **test scope** per object (what to test in QAS), with a CSV.
- **Agent output check** for code written by a coding agent: referenced Z objects exist, released APIs only, authority check where data changes, no errors, and nothing new introduced.

**Version Compare and Documentation**
- **Compare a transport or a whole package** between two systems (batches of 20, 3 reads at a time): changed first, then missing, not readable and identical, with a CSV and a Diff link per object.
- **Logic changes only** (off by default): comments, blank lines, indentation and keyword case are ignored.
- **Documentation**: a section for outbound calls (HTTP / REST clients and RFC destinations), and an optional "Used by" section (off by default; one where-used read).

**Look and fit**
- Softer dark mode (lighter background, calmer header), tighter spacing for 14-inch laptops (1366 × 768 and 1440 × 900), and an Overview tile "New in 1.0.3" that lists these additions.

### Fixed
- **Show line › Open in SAP landed on an empty "ABAP Search" list ("No Data").** Fixed for good in the final release: Open in SAP no longer uses Code Search; it opens the object in display and copies the line for Ctrl+F (see above).
- **Other ways** next to Open in SAP on a real system: Eclipse ADT at the exact line (not yet validated on a live system) – without changing the Settings default.
- **Data Preview HTTP 400** (`"DE" is not allowed here`, `text literal … longer than 255 characters`) in Interface Monitor (IDoc errors, EDIDC) and Batch Jobs: every Data Preview statement is now sent as lines of at most 255 characters, broken only between words and never inside a quoted literal or comment.
- **Batch Jobs**: job names are read 25 per statement (was 100), so statements stay short.

### Changed
- **qRFC and tRFC monitors** read only queues matching X\*, Y\*, Z\* by default, filtered in SAP (QNAME LIKE). tRFC uses the same patterns on destination or function module. Patterns in Settings → Monitoring; an "All queues" switch on both screens and in Settings.
- **Search and status chips** on the IDoc, qRFC, tRFC and proxy lists; the last search and filter are kept per screen. Reports and CSVs use the filtered list.
- **Email drafts**: "Attach CSV for the mail app" switch, off by default (default in Settings → Email recipients), so "Open in mail app" no longer downloads a CSV every time. The Outlook draft (.eml) keeps the CSV inside the message.
- **SQL score** (scoring change, on purpose): the object score is the lower of the average and the worst statement, and at most 69 when any statement has an error (Q01 SELECT in a loop, Q05 / Q06 full scan on a large table, Q17 unbounded read). SQL & Performance and the Code Check headline name the statement and line that set it. Objects with one serious statement now score 69 instead of their average (for example 98 → 69) and fail the default quality gate of 70.
- **Package mode is now Inventory** (Code Check: Object · Inventory · Transport). One package scans and exports exactly as before. New: name range or namespace, "all objects" with the object count and scan time first, batches with Pause / Resume, clean core level and score and SQL score per object, an A–D object count bar (SAP clean core level labels), worst-first sorting, keep / retire tags, clean core usages CSV, Excel workbook, and dated **snapshots** (saved by you, up to 12 per system, exportable) with **Compare with a snapshot** (new, retired, changed, level moved) and a "last snapshot 30+ days ago" hint. No trend chart.
- **Transport pre-check**: the same clean core and SQL card (headline, A–D bar, CSV) and the objects worst first.
- **Declutter**: tool banners shrink to one line after the first visit ("What is this?" opens them); Code Check keeps Export and Send for rework as buttons and moves Copy for coding agent, Before / after bundle, ATC results and Unit test starter into **More**; the fix tier filter sits next to the category chips; Program X-ray folds zero counts into one muted line; the first 3 findings show their rewrite, the rest are collapsed with Expand all.
- **Overview**: "At a glance" tiles (connection, interfaces, inventory snapshot, pinned objects) from what the browser already knows – no extra reads in SAP; the connection test collapses when everything is OK.
- **Look**: light banners instead of dark navy, KPI tiles and finding cards with colour accents instead of full fills, more whitespace, a softer dark mode.
- **Load guard**: at most 3 requests to one SAP system at a time, for every screen.

### Added – released APIs, internal APIs and released CDS (information only)
- **Released APIs card** in Code Check › Clean core: every SAP object the code uses (tables, CDS views, function modules, classes, interfaces, BAdIs) with its release state – released API, classic API, deprecated, internal / not released, database table – and a proposal for each internal API (SAP's successor where known).
- **Released CDS check**: how many SAP data reads use released CDS views and which read database tables directly, each with the released CDS view to use instead.
- Rated with SAP's released-API list when it is loaded (Settings → Advanced; not listed = not released), otherwise with CoreScope's list, and labelled so. Released API CSV export.
- Information only: no score, level or quality gate changes.

### Added – review follow-ups
- **"Why this level?"** under the clean core level: the usage that set it, its line and released successor.
- **SARIF export (CI)** in Code Check › More: findings as a SARIF 2.1.0 file for GitHub, Azure DevOps, Jenkins or SonarQube (file only).
- **SQL score notice** (one time, per browser): where the 1.0.3 SQL score rule lowered an object's score, the SQL line says what changed and the score it had before.
- **Partial results, never silent**: Inventory names the objects whose source could not be read and SAP's answer (for example a missing S_DEVELOP authorization) instead of a muted one-liner.
- **Browser-wide load guard**: the limit of 3 requests to one SAP system now holds across all CoreScope tabs and the side panel together (each page keeps its own limit too).
- **Filter on** chip on the monitor lists when a search or status filter is active, also when it was kept from the last visit.
- **A–D bar** shows the level letter on every segment; labels and small text are at least 12 px.

### Added – SAP direct navigation (one framework for every SAP link)
- **One place for every link into S/4HANA** (`src/lib/nav.js`): objects, source lines, IDocs, queues, tRFC, jobs, dumps, tables and documents. All 21 existing SAP links (WE02, BD87, WE05, SMQ1/SMQ2, SM58/SM59, SXMB_MONI, SRT_MONI, SWI2_DIAG, SWPR, SLG1, ST22, SU53, SU24, SE16N, SE18/SMOD/SE80, X-ray Web GUI, transaction start) now use it, with the same labels and the same SAP GUI for HTML addresses as before.
- **Show line › Open in SAP**: a button next to Copy and Download in every Show line dialog (Code Check, Clean core, SQL & Performance, X-ray, Explain, profiler). (Final release: opens the object and copies the line – see above. The first 1.0.3 build used SAP GUI Code Search.) Settings → Advanced → "Show line › Open in SAP" switches to "Eclipse ADT – exact line" (`adt://SID/…#start=line,0`). Hidden for pasted code and snippets; in the demo system it explains the route instead of opening SAP.
- **Batch Jobs**: SM37 button on the job detail with the job name filled in. **Where's my document?**: VA03, VL03N and VF03 open with the document number filled in.
- **X-ray › Web GUI** opens classes in SE24 and function modules in SE37 (programs stay in SE38).
- No extra requests to SAP: links are built from what CoreScope already read.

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
