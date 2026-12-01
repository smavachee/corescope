<p align="center"><img src="images/brand/logo.png" width="560" alt="CoreScope – Developer Tools for ABAP and SAP S/4HANA®"></p>

<p align="center"><b>One read-only screen with the technical context an ABAP developer actually needs – instead of six T-codes.</b><br>
Google Chrome extension · non-production SAP systems only (DEV / QAS / PRE) · free, proprietary (closed-source)</p>

<p align="center">
<a href="https://chromewebstore.google.com/detail/dppgfplhfagjljkggcfjgoaccefncgpj">Chrome Web Store</a> ·
<a href="CONFIG_GUIDE.md">Configuration guide</a> ·
<a href="PRIVACY.md">Privacy</a> ·
<a href="TERMS.md">Terms of use</a> ·
<a href="https://github.com/smavachee/corescope/issues">Issues & ideas</a>
</p>

---

## What's new in v1.0.1

- **Wildcard search** in every object field – type `Z*SALES*` or `ZSD_*` and pick the program, class, function module, CDS view, transaction or table from the list. One hit opens directly; an unknown exact name offers "Did you mean" matches.
- No new permissions; guardrails, principles and data handling are unchanged.

## Included since v1.0.0

- First public release on the Chrome Web Store.
- Five pillars on one screen: **Discover · Build · Optimize · Operate · Support**.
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

## Five pillars, one screen

| Pillar | Tools |
|---|---|
| **Discover** | Program X-ray, Enhancement Finder, Code Scanner, Field Where-Used, Usage Explorer |
| **Build** | Code Check & Tuning, Clean Core preview, Code Assistant, Documentation, Repository, Script Library, ABAP Unit Starter, Table Data Loader |
| **Optimize** | SQL Analyser, Execution Profiler, Runtime & Volume, Legacy Hotspots |
| **Operate** | Interface Monitor (IDocs, qRFC, tRFC, proxies, workflow), Batch Jobs, Where's my document? |
| **Support** | Dump, authorization and activation explainers, Version Compare |

Every tool is self-explanatory – there is no manual per feature, only a one-time [configuration guide](CONFIG_GUIDE.md).

| Program X-ray | Code Check & Tuning |
|---|---|
| ![Program X-ray](images/features/2_xray.png) | ![Code Check & Tuning](images/features/3_codecheck.png) |
| **Interface Monitor** | **Batch Jobs** |
| ![Interface Monitor](images/features/4_monitor.png) | ![Batch Jobs](images/features/5_jobs.png) |

## ✨ Optional AI Plugin

Out of the box, CoreScope runs completely standalone with local, rule-based checks. To unlock higher contextual accuracy for scripts, library patterns, code reviews and root-cause suggestions, enable the **AI Plugin** in Settings and connect the AI provider your organization uses (OpenAI-compatible incl. SAP AI Core proxy, Azure OpenAI, Anthropic). Reference patterns then offer **Review with the AI Plugin**.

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
| Guardrail | T000-CCCATEGORY – a production client blocks the system |

**Authorizations:** your existing ADT / developer role (Data Preview checks S_TABU_NAM / S_TABU_DIS). A missing authorization disables only the affected feature.

**Browser permissions:** `storage`, `scripting`, `sidePanel`, `clipboardRead`; host access is optional and requested only for each SAP host you add (and for your AI endpoint, if you enable the AI Plugin).

## Known limitations in v1.0

Please check this list before logging an issue – these are known v1 scope boundaries:

- **Browser:** Google Chrome 116 or later only. Microsoft Edge, Brave and other Chromium browsers are planned for upcoming releases.
- **Systems:** SAP S/4HANA with the ABAP Development Tools (ADT) services active (SICF `/sap/bc/adt`). Built for SAP S/4HANA 2022 (ABAP 7.57); other releases may work with rule results that differ. SAP BTP ABAP environment and SAP ECC are not supported in v1.0.
- **Production:** always blocked by design (see above) – this is not a bug.
- **Read-only:** CoreScope shows and explains; reprocessing, restarts and changes are done in SAP via the links it offers.
- **Accuracy:** generated code and recommendations are rule-based approximations (see above).
- **Authorizations:** views that need a table you are not allowed to read stay empty or show a hint.
- **Relay transport:** if the browser cannot use your SAP session directly, CoreScope needs one open tab of the SAP host.
- **Language:** user interface in English.

## Support & feedback

- Bugs and ideas: [GitHub Issues](https://github.com/smavachee/corescope/issues) – please include the CoreScope version (Settings → About), browser version and SAP release, and remove system names, user names and business data from screenshots.
- Contact: s.mavachee@gmail.com

## Version history

| Version | Date | Notes |
|---|---|---|
| **v1.0.1** | 2026-12 | Wildcard search (`Z*SALES*`) in every object field |
| v1.0.0 | 2026-12 | Initial release – Google Chrome, non-production DEV / QAS / PRE, five pillars, optional AI Plugin |

---

<sub>CoreScope is free, proprietary (closed-source) software – see the [Terms of use](TERMS.md). © 2026 SunilMavachee.<br>
SAP, SAP S/4HANA, ABAP and other SAP products and services mentioned herein as well as their respective logos are trademarks or registered trademarks of SAP SE (or an SAP affiliate company) in Germany and other countries. CoreScope is an independent tool and is not affiliated with, sponsored by or endorsed by SAP SE.</sub>
