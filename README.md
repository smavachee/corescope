<p align="center"><img src="images/brand/logo.png" width="560" alt="CoreScope – Developer Tools for ABAP and SAP S/4HANA"></p>

<p align="center"><b>One read-only screen with the technical context an ABAP developer actually needs – instead of six T-codes.</b><br>
Chrome extension for Google Chrome, Microsoft Edge, Brave and other Chromium browsers · non-production SAP systems only (DEV / QAS / PRE) · free, proprietary (closed-source)</p>

<p align="center">
<a href="https://chromewebstore.google.com/detail/dppgfplhfagjljkggcfjgoaccefncgpj">Chrome Web Store</a> ·
<a href="CONFIG_GUIDE.md">Configuration guide</a> ·
<a href="PRIVACY.md">Privacy</a> ·
<a href="TERMS.md">Terms of use</a> ·
<a href="https://github.com/smavachee/corescope/issues">Issues & ideas</a>
</p>

---

## What's new in v1.0.4

Less searching before a cutover, code checks without a system, and a calmer screen. Still read-only, still 12 menu entries, no new browser permissions, no scoring change.

- **Cutover list** (Code Check → Transport): paste up to 50 requests and get one table, worst first. Each verdict is the one from the request's own pre-check; click a request to open it. CoreScope shows the number of requests and objects before it reads anything.
- **Check code from files** (Code Check and Inventory): drop source files or an abapGit ZIP. Same rules and scores as from the system, no SAP read, nothing is uploaded.
- **OData and $batch errors** (Explain): paste the response from the browser. Failed requests come first, each with cause, fix and the place to look.
- **Dynamic calls** (X-ray, Documentation, release risk): calls whose target is a variable, with the line and the values the code assigns. The where-used list does not show them.
- **SAP Community link** beside each SAP Note link, marked as community content.
- **SEGW project scan** finds all four classes (DPC, DPC_EXT, MPC, MPC_EXT), also for project names ending in _SRV and for renamed classes.
- **SQL score explained**: Code Check rates the code alone; SQL & Performance also reads table keys and indexes, so its score can be lower.
- **Made for 14-inch laptops**: one-line banners, compact tiles, softer dark mode, and findings start higher on the screen.

## Earlier versions

**v1.0.3**: Open in SAP in one reused tab with the line copied; security rules X04–X10 and a security row in the quality gate; privacy check before anything leaves the browser; release risk, test scope and agent output check; Inventory with CDS check, suggested keep / retire and executive PDF; Version Compare by transport or package; Edge, Brave and other Chromium browsers supported.

**v1.0.2**: 4 pillars and 12 menu entries; S/4HANA readiness, package scan and transport pre-check in Code Check; Ask CoreScope; approval emails with a quality gate; guardrails and role profiles.

Details in the [CHANGELOG](CHANGELOG.md).

## Included since v1.0.0

- First public release on the Chrome Web Store.
- Pillars on one screen – since v1.0.2: **Discover · Build · Operate · Support**.
- **Non-production guardrail** – DEV, QAS and PRE only; production is blocked by three independent checks.
- **Optional AI Plugin** – off by default; higher contextual accuracy for scripts, library patterns, code reviews and root-cause suggestions.
- Built-in demo system – try every view without a connection.

## 4 core principles

| | Principle | What it means |
|---|---|---|
| 🔒 | **Read-Only** | Only ADT reads and Data Preview SELECTs are sent – anything else is refused before it leaves the browser. Nothing is changed or installed in SAP. |
| 🛡️ | **Your Existing Authorizations** | Runs in your own logged-on SAP session. No extra users, no stored passwords – SAP checks every request against your roles. |
| 🚫 | **Strict Zero-Data Policy** | No CoreScope server, no telemetry, no tracking. Settings and results stay in your browser; monitors read header and status only. |
| 🤝 | **Complements Standard SAP** | Works alongside ADT, SAP GUI and the standard monitors rather than replacing them – some overlap is natural, but actions such as reprocessing or queue restarts always stay in SAP, one link away. |

## Non-production only – DEV, QAS, PRE

CoreScope refuses production before any request is sent. Three independent checks:

1. **Tier** – every system gets DEV, QAS or PRE in Settings. PRD is refused; a system without a tier is blocked.
2. **Production-looking name** – if the label, SID or host contains `prd`, `prod`, `production`, `live` or a P-SID (P01 …), the system is blocked even with tier DEV/QAS/PRE. Only if you tick **Non-prod? Confirm** for that system (for names such as `product-dev`) is it allowed. Pre-production names such as `preprod` are recognised.
3. **Client role** – on first contact CoreScope reads T000: a production client (role "P") is refused. This check cannot be overridden.

## Four pillars, 12 entries, one screen

| Pillar | Menu entries | Inside |
|---|---|---|
| **Discover** | Program X-ray · Code Scanner · Where-used (fields & structures, variables & parameters, enhancements & exits) | X-ray is the hub for an object (check, readiness, clean core, hotspots, docs, unit test, jobs) and maps Z transactions; Where-used takes TABLE-FIELD, STRUCTURE-FIELD, TVARVC / sets / parameter tables and the exits and BAdIs of a transaction |
| **Build** | Code Check · SQL & Performance · Documentation · Library | Code Check: Findings, S/4HANA readiness, Clean core, Hotspots, Ask CoreScope – for an object, packages, files, a transport or a cutover list; Export, Copy for coding agent, before / after bundle, ATC results. SQL & Performance: SQL Analyser, Execution Profiler, Runtime & volume |
| **Operate** | Interface Monitor · Batch Jobs · Where's my document? | IDocs, qRFC, tRFC, proxies, workflow items |
| **Support** | Explain · Version Compare | Explain: dumps, SU53, activation errors, OData and $batch errors, recent dumps. Version Compare: with change check |
| **On every screen** | | Quick entry with wildcard search, Ask CoreScope (tab of Code Check; header button, Overview tile and X-ray open it), SAP deep links, non-production guardrail, demo system, recent and pinned objects, role profiles |

Every tool is self-explanatory – there is no manual per feature, only a one-time [configuration guide](CONFIG_GUIDE.md).

![Overview](images/features/1_overview.png)

| Program X-ray | Code Check |
|---|---|
| ![Program X-ray](images/features/2_xray.png) | ![Code Check](images/features/3_codecheck.png) |
| **S/4HANA readiness** | **Ask CoreScope** |
| ![S/4HANA readiness](images/features/9_readiness.png) | ![Ask CoreScope](images/features/8_ask_corescope.png) |
| **Transport pre-check** | **Approval email and quality gate** |
| ![Transport pre-check](images/features/12_transport.png) | ![Approval email](images/features/10_approval_email.png) |
| **Interface Monitor** | **Batch Jobs** |
| ![Interface Monitor](images/features/4_monitor.png) | ![Batch Jobs](images/features/5_jobs.png) |
| **Open in SAP – one tab, line copied** | **Before you release** |
| ![Open in SAP](images/features/16_open_in_sap.png) | ![Before you release](images/features/13_before_you_release.png) |
| **Inventory** | **CDS check** |
| ![Inventory](images/features/14_inventory.png) | ![CDS check](images/features/15_cds_check.png) |
| **Cutover list** | **Code from files or an abapGit ZIP** |
| ![Cutover list](images/features/18_cutover_list.png) | ![Code from files](images/features/19_code_from_files.png) |
| **OData and $batch errors** | **Version Compare for a package** |
| ![OData errors](images/features/20_odata_errors.png) | ![Version Compare](images/features/17_version_compare.png) |
| **Explain** | **Library** |
| ![Explain](images/features/11_explain.png) | ![Library](images/features/6_library.png) |

Screenshots show the built-in sample data on a fictitious S/4HANA DEV system (S4D, client 100); names, addresses and figures are invented.

## ✨ Optional AI Plugin

Out of the box, CoreScope runs completely standalone with local, rule-based checks. To unlock higher contextual accuracy for scripts, library patterns, code reviews and root-cause suggestions, enable the **AI Plugin** in Settings and connect the AI provider your organization uses (OpenAI-compatible incl. SAP AI Core proxy, Azure OpenAI, Anthropic). The **Ask CoreScope** tab can then also ask the AI Plugin, and reference patterns offer **Review with the AI Plugin**.

- **Disabled by default.** Enable it only if your organization permits sending ABAP code to that provider.
- **Only what you submit:** your question and the code snippet you are asking about – never SAP table data, never to a CoreScope server.
- **Consent per session**, API key stored only in your browser, and ABAP in the answer cross-checked offline.

![AI Plugin settings](images/features/7_ai_plugin.png)

## Accuracy of generated recommendations

Live system metadata is read directly from your SAP session. Tool-generated code and screen recommendations, however, are rule-based approximations and may vary by SAP release and version. Because CoreScope runs as a standalone browser extension, results may not always be 100% accurate – for higher precision you may enable the optional AI Plugin in Settings (if permitted by your organization). **Always validate in DEV, QAS or PRE before use.**

## Install

1. Install **CoreScope** from the [Chrome Web Store](https://chromewebstore.google.com/detail/dppgfplhfagjljkggcfjgoaccefncgpj).
2. Follow the one-time [configuration guide](CONFIG_GUIDE.md): add your DEV, QAS or PRE system, allow access to that host, run the connection test.
3. Not connected yet? The built-in **demo system** shows every view with sample data.

## What CoreScope reads

| Purpose | Access |
|---|---|
| Source, search, discovery | `GET /sap/bc/adt/...` |
| Repository, DDIC, monitoring | `POST /sap/bc/adt/datapreview/freestyle` – SELECT only; anything else is refused before sending |
| IDocs | EDIDC, EDIDS, TEDS2, EDIFCT – no segment data |
| Queues, tRFC, proxies | TRFCQOUT, TRFCQIN, ARFCSSTATE, SXMSPMAST – header and status only, no payload |
| Batch jobs | TBTCO, TBTCP |
| Transport pre-check, cutover list, release risk | E070, E07T, E071 – request header, text and object list; the same objects in other requests (overwrite / overtake warning) |
| Agent output check | TADIR – do the referenced Z objects exist |
| Documentation › Used by (optional) | where-used index (CROSS / WBCROSSGT) – own objects only |
| Z transaction map | TSTC, TSTCT, TSTCP, D020S, D020T – transaction, program and screens |
| SEGW project scan | TADIR, and `/IWBEP/I_SBD_GA` (SEGW's own class list) only when the names do not match |
| Code from files | Your files, read in the browser – no SAP read, no upload |
| Usage-based scoping (optional) | SUSG / SCMON usage tables, or a CSV you export |
| Recent dumps, ATC results | `GET /sap/bc/adt/runtime/dumps`, `GET /sap/bc/adt/atc/results` – read only |
| Guardrail | T000-CCCATEGORY – a production client blocks the system |
| Released-API list (optional) | One GET to `raw.githubusercontent.com/SAP/abap-atc-cr-cv-s4hc` when you load it in Settings – nothing about you is sent |

**Blocked data sources:** HR (`PA*`, `PB*`, `PCL*`, `HRP*`), bank and payment tables, user and RFC credentials are never read by default – editable in Settings → Privacy & guardrails. **Request log:** every call CoreScope sends is listed in Settings with time, system, URL and whether it was allowed – it stays in your browser.

**Authorizations:** your existing ADT / developer role (Data Preview checks S_TABU_NAM / S_TABU_DIS). A missing authorization disables only the affected feature.

**Browser permissions:** `storage`, `unlimitedStorage` (for the optional released-API list), `scripting`, `sidePanel`, `clipboardRead`; host access is optional and requested only for each SAP host you add (and for your AI endpoint or `raw.githubusercontent.com`, only if you use them).

## Known limitations in v1.0.x

Please check this list before logging an issue – these are known v1 scope boundaries:

- **Browser:** Google Chrome 116 or later, Microsoft Edge, Brave and other Chromium browsers (install from the Chrome Web Store; in Edge allow extensions from other stores). Where a browser has no side panel, CoreScope opens in a tab.
- **Systems:** SAP S/4HANA with the ABAP Development Tools (ADT) services active (SICF `/sap/bc/adt`). Built for SAP S/4HANA 2022 (ABAP 7.57); other releases may work with rule results that differ. SAP BTP ABAP environment and SAP ECC are not supported in v1.0.
- **Production:** always blocked by design (see above) – this is not a bug.
- **Read-only:** CoreScope shows and explains; reprocessing, restarts and changes are done in SAP via the links it offers.
- **Accuracy:** generated code and recommendations are rule-based approximations (see above).
- **Authorizations:** views that need a table you are not allowed to read stay empty or show a hint.
- **Relay transport:** if the browser cannot use your SAP session directly, CoreScope needs one open tab of the SAP host.
- **Language:** user interface in English.
- **To verify per landscape (v1.0.4):** the cutover list with your own requests, the SEGW project scan (`/IWBEP/I_SBD_GA`) and the SAP Community link. Earlier items: the SE11 start fields of the Open in SAP table link, the E070 / E071 join for the overwrite warning, TADIR and the where-used index through Data Preview, reading E070 / E071 (transport pre-check), D020S (screens), SUSG / SCMON (usage) through Data Preview, the ADT dumps feed and the ATC results feed with normal developer roles. Each feature says so on screen and falls back (object mode, CSV import, paste box, ATC in ADT) when your role cannot read them.
- **Readiness rules** cover the most common simplification items in custom code; the official result stays SAP's Custom Code Migration app / ATC with the S/4HANA readiness checks.

## Support & feedback

- Bugs and ideas: [GitHub Issues](https://github.com/smavachee/corescope/issues) – please include the CoreScope version (Settings → About), browser version and SAP release, and remove system names, user names and business data from screenshots.
- Contact: s.mavachee@gmail.com

## Version history

| Version | Date | Notes |
|---|---|---|
| **v1.0.4** | 2026-12 | Cutover list; code from files or an abapGit ZIP; OData and $batch errors; dynamic calls; SAP Community link; SEGW scan finds all four classes; layout for 14-inch laptops – see [CHANGELOG](CHANGELOG.md) |
| v1.0.3 | 2026-12 | Open in SAP in one tab with the line copied; security rules X04–X10 and a security gate; privacy check; release risk, test scope and agent output check; Inventory with CDS check, SEGW scan (Beta), keep / retire and executive PDF; Version Compare by transport or package; SQL score fix; Edge and Brave support – see [CHANGELOG](CHANGELOG.md) |
| v1.0.2 | 2026-12 | 4 pillars / 12 entries; S/4HANA readiness, package scan and transport pre-check in Code Check; fix tiers, coding-agent hand-off, change check; Z transaction map, dead-code finder, recent dumps; released-API list; blocked data sources, request log, role profiles; Table Data Loader removed – see [CHANGELOG](CHANGELOG.md) |
| v1.0.1 | 2026-12 | Wildcard search (`Z*SALES*`) in every object field |
| v1.0.0 | 2026-12 | Initial release – Google Chrome, non-production DEV / QAS / PRE, five pillars, optional AI Plugin |

---

<sub>CoreScope is free, proprietary (closed-source) software – see the [Terms of use](TERMS.md). © 2026 SunilMavachee.<br>
SAP, SAP S/4HANA, ABAP and other SAP products and services mentioned herein as well as their respective logos are trademarks or registered trademarks of SAP SE (or an SAP affiliate company) in Germany and other countries. CoreScope is an independent tool and is not affiliated with, sponsored by or endorsed by SAP SE.</sub>
