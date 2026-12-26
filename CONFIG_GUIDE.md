# CoreScope v1.0.4 – Configuration Guide

One-time setup, about 10 minutes. Steps 1–5 are for everyone; steps 6–10 tune CoreScope for your team. After that, every tool is self-explanatory.

## What you need
- **Google Chrome 116 or later, Microsoft Edge, Brave or another Chromium browser** (all install from the Chrome Web Store; in Edge turn on "Allow extensions from other stores")
- An SAP S/4HANA® **non-production** system – DEV, QAS or PRE. Production is always blocked.
- Your normal developer user (the one you use for ADT in Eclipse)
- The system's HTTPS address that opens `/sap/bc/adt/discovery` in the browser – see **Find your SAP URL** below

| Check | Where | Why |
|---|---|---|
| ADT services active | SICF → `/sap/bc/adt` | CoreScope reads source and objects through ADT (GET only) |
| Data Preview allowed | Data Preview works for you in Eclipse | Monitors and lookups use read-only SELECTs |
| Logged on in Chrome | Open the system address once | CoreScope uses your browser session; no password is stored |

### Find your SAP URL (SMICM)
1. In SAP GUI, start transaction **SMICM**.
2. Menu **Goto → Services**.
3. Find the row with Protocol **HTTPS** and a tick in **Active**. Note its **host name** and **port** (for example `s4dhost.example.com` and `44300`).
4. Your URL is `https://<host>:<port>`. Test it: open `https://<host>:<port>/sap/bc/adt/discovery` in the browser and log on – an XML page means ADT is reachable.
5. No active HTTPS row, or the host name does not open from your PC (internal name)? Ask Basis for the HTTPS address of the system. CoreScope uses HTTPS only.

![SMICM › Goto › Services](images/config/14_smicm_services.png)

Nothing is installed in SAP. To try CoreScope first, the built-in **Demo system** works without any connection.

## Step 1 – Add CoreScope from the Chrome Web Store
1. Open [chromewebstore.google.com](https://chromewebstore.google.com) and search **CoreScope ABAP** – ①.
2. Open **CoreScope – Developer Tools for ABAP and SAP S/4HANA** – ②.
3. Click **Add to Chrome** – ③, then **Add extension**.

![Chrome Web Store](images/config/01_store.png)

## Step 2 – Pin and open CoreScope
1. Click the puzzle icon in the toolbar and pin CoreScope.
2. Click the CoreScope icon; the popup opens with **System** – ① set to the Demo system.
3. Click **Open CoreScope** – ② for the full page, or **Side panel** – ③ to keep it beside SAP.
4. Click **Settings** – ④ for the next step.

![Popup](images/config/02_popup.png)

## Step 3 – Add your non-production systems (DEV / QAS / PRE)
CoreScope contacts a system only if all three guardrails pass: the **tier** is DEV, QAS or PRE; the **name** does not look like production; and the **T000 client role** is not production.

1. Settings → **Systems** → **+ Add system** – ①.
2. Enter a label, the **URL** – ② (`https://host:port`), client and SID.
3. Set **Tier** – ③ to DEV or QAS, or **PRE** – ④ for pre-production. PRD is refused.
4. If the label, SID or host contains `prd`, `prod`, `live` or a P-SID, the row turns red and the system stays blocked. Only if it really is non-production (e.g. `mycorp-live-sbx`), tick **Non-prod? Confirm** – ⑤.
5. Click **Save systems** – ⑥ and **Allow** when Chrome asks for access to that host.
6. Optional: click **Test** – ⑦ for a quick check.

![Systems and guardrails](images/config/03_systems.png)

The T000 production-client check runs on first contact and can never be overridden.

## Step 4 – Test the connection
1. Open CoreScope and pick your system in the switcher – ①.
2. On **Overview**, click **Test connection** – ②.
3. Wait for the **OK** rows – ③: Discovery, Program source, Repository search, Data Preview.

![Connection test](images/config/04_test.png)

## Step 5 – Run your first tool in the side panel
1. Open an SAP tab, then CoreScope icon → **Side panel**.
2. Click **Program X-ray** – ① in the left rail.
3. Type a program, class or function module – ②.
4. Click **Read from &lt;SID&gt;** – ③; the fact sheet appears below.

Every tool works the same way: pick an object, read it from SAP, review. Not sure of the exact name? Type a pattern such as `Z*SALES*` or `ZSD_*` and pick from the list.

![Program X-ray in the side panel](images/config/05_xray_sidepanel.png)

## Step 6 – Set your team rules
1. Settings → **Advanced** → **Code check & team rules** → pick your **ABAP release** – ①.
2. Keep **Modern syntax in rewrites** – ② ticked on 7.40 or higher.
3. Enter **Hardcoded values to flag** – ③, e.g. your company codes and plants.
4. Adjust **Forbidden statements** – ④ and the limits – ⑤, then **Save settings**.

![Team rules](images/config/06_team_rules.png)

## Step 7 – Configure the AI Plugin (optional)
Out of the box CoreScope runs standalone with local, rule-based checks. The AI Plugin adds higher contextual accuracy for scripts, library patterns, code reviews and root-cause suggestions.

> **Enable it only if your organization permits** sending ABAP code to the AI provider. CoreScope then sends only what you explicitly submit – your question and the code snippet – directly to your provider, after consent. Never SAP table data, never to a CoreScope server.

1. Settings → **AI Plugin (optional)** → tick **Enable AI Plugin** – ①.
2. Read the disclaimer – ②.
3. Choose the **Provider** – ③ and enter model and endpoint URL.
4. Paste the **API key** – ④; it stays in this browser profile only.
5. Click **Save & test** – ⑤ and allow access to the endpoint when Chrome asks.

| Provider | Enter |
|---|---|
| OpenAI-compatible (incl. SAP AI Core proxy, local LLM) | Model, endpoint URL, API key |
| Azure OpenAI | Deployment, endpoint URL, API key |
| Anthropic | Model, API key |

![AI Plugin settings](images/config/07_ai_plugin.png)

Once enabled, reference patterns in the Library show **✨ Review with the AI Plugin**, and the **Ask CoreScope** tab of Code Check offers **also ask the AI Plugin**.

## Step 8 – Share settings with the team
1. Settings → **Advanced** → **Share with the team** → **Export team rules, library, parameter tags** – ①.
2. Colleagues load the file with **Choose File** – ②.
3. Click **Save settings** – ③.

The file holds no system data and no credentials.

![Share with the team](images/config/08_share.png)

## Step 9 – Role profile and guardrails (new in v1.0.2)
1. Settings → **Role profile**: pick **Developer**, **Support** or **Architect** to show only the menu entries your role needs, or **Everything**. The menu shows "show all" while a profile is active.
2. Settings → **Privacy & guardrails** → **Blocked data sources**: the default list keeps HR, bank, payment and credential tables out of every Data Preview read. Add your own sensitive tables (comma separated, `*` as wildcard).
3. **Show result rows in the SQL console by default** is off: the console shows counts and timing, rows appear only when you click **Show rows**.
4. The **Request log** below lists every call CoreScope sent – export it as CSV for an audit or clear it.

![Role profile](images/config/10_role_profile.png)

![Privacy and guardrails](images/config/12_guardrails.png)

## Step 10 – Released-API data and usage data (optional, new in v1.0.2)
1. Settings → **Advanced** → **Released-API data (SAP)**: pick your release (PCE files for S/4HANA on-premise / private cloud) and click **Download from SAP's repository**, or **Import file…** if you downloaded it yourself. Clean core and the Z transaction map then show SAP's release state and successors.
2. For usage-based scoping in **Code Check → Inventory**, click **Read from system** (SUSG / SCMON tables) or export usage data in transaction SUSG and use **Import CSV**.

## Step 11 – Email recipients and quality gate (optional, new in v1.0.2)
1. Settings → **Email recipients**: enter the address of each team (several addresses separated by `;`), an optional Cc (for example the architect) and which draft the team is the default for – ticket replies, interface failures, batch job failures or rework requests. Click **Save settings**.
2. Settings → **Advanced** → **Quality gate**: the limits behind **Send for rework / Approval email** in Code Check – max. errors, warnings and S/4HANA readiness findings, min. clean core and SQL score, max. hotspots and (new in v1.0.3) **max. security findings** (rules X01–X10, default 0).
3. No mail account or sign-in is needed. **Open in mail app** uses the default mail program of the PC (Windows: Settings → Apps → Default apps → Email, for example Outlook). **Outlook draft (.eml)** downloads a ready message with the attachments – open it and Outlook shows it as a new draft. If your browser asks where to save downloads, allow automatic downloads for CoreScope.
4. Long texts: a mail link holds about 2,000 characters. When a draft is longer, CoreScope shortens the link text and puts the full text on the clipboard – or use **Outlook draft**, which has no limit.

![Email recipients](images/config/11_email_recipients.png)

![Quality gate](images/config/13_quality_gate.png)

## Step 12 – Open in SAP and the privacy check (new in v1.0.3)
1. Settings → **Advanced** → **Show line › Open in SAP**: **SAP GUI – open the object, line copied for Ctrl+F** (default) or **Eclipse ADT – exact line** (not yet validated on a live system). With SAP GUI, Open in SAP opens the object in SE38 / SE24 / SE37 display in one reused SAP tab; press Ctrl+F, paste and Enter to land on the line. If your browser blocks clipboard access, allow it for CoreScope.
2. The **privacy check** needs no setup. Before code or text goes to the AI Plugin, a coding agent or an email draft, CoreScope looks for passwords, API keys, IBANs, email addresses and personnel numbers. Only when it finds one does a dialog appear: **Mask and continue**, **Continue as is** or **Cancel**.

## Checks to run once per landscape (v1.0.4)
| Feature | Needs | If it fails |
|---|---|---|
| Transport pre-check | Data Preview on E070, E07T, E071 | Check single objects in Object mode |
| Z transaction map – screens | Data Preview on D020S, D020T | The map shows everything except the screen list |
| Usage-based scoping | Data Preview on SUSG / SCMON tables | Import a CSV export instead |
| Recent dumps | ADT runtime dumps feed (ST22 display authorization) | Paste the dump text into Explain |
| ATC results | ADT ATC results feed | Use ATC in ADT |
| Release risk (overwrite / overtake) | Data Preview on E070 and E071 for other requests | The transport pre-check itself still runs |
| Agent output check | Data Preview on TADIR | The other four checks still run |
| Documentation › Used by | Where-used index readable | Leave Used by off |
| Cutover list | Data Preview on E070, E07T, E071 | Check the requests one by one, or check exported files |
| SEGW project scan | Data Preview on TADIR; for renamed classes also /IWBEP/I_SBD_GA | Check the classes in Object mode |
| Open in SAP › table link | SE11 opens with the table filled in | Type the table name in SE11 |

## About, principles and terms
Settings → **About** (or popup → **About**) shows the 4 core principles – Read-Only, Your Existing Authorizations, Strict Zero-Data Policy, Complements Standard SAP – with the accuracy note, supported browser, terms, trademark notice and links to this guide, the privacy policy and the issue tracker.

![About CoreScope](images/config/09_about.png)

## Done when
- [ ] CoreScope pinned and the popup opens
- [ ] Each DEV / QAS / PRE system saved with its tier; production-looking names confirmed only where truly non-production
- [ ] Connection test shows OK rows
- [ ] Program X-ray reads an object from your system
- [ ] Team rules saved (and shared, if used)
- [ ] AI Plugin tested (only if your organization permits)
- [ ] Role profile picked and blocked data sources reviewed

## Quick fixes
| Problem | Fix |
|---|---|
| Discovery fails | Open the system address in Chrome and log on, then test again |
| "Access to the SAP host was not granted" | Settings → **Save systems** again and click **Allow** |
| "looks like production" | The name contains prd / prod / live / a P-SID – tick **Non-prod? Confirm** only if it really is DEV, QAS or PRE |
| "production client (T000 role P)" | The client is production – by design, CoreScope will not connect |
| Data Preview row not OK | Missing table authorization – only the matching features are disabled |
| Only sample data shown | The switcher is on the Demo system – pick your system (Step 4) |

<sub>SAP, SAP S/4HANA and ABAP are trademarks or registered trademarks of SAP SE in Germany and other countries. CoreScope is an independent tool, not affiliated with SAP SE.</sub>
