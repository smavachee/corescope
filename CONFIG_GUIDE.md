# CoreScope v1.0.1 – Configuration Guide

One-time setup, about 10 minutes. Steps 1–5 are for everyone; steps 6–8 tune CoreScope for your team. After that, every tool is self-explanatory.

## What you need
- **Google Chrome 116 or later** (Edge, Brave and other Chromium browsers are planned for upcoming releases)
- An SAP S/4HANA® **non-production** system – DEV, QAS or PRE. Production is always blocked.
- Your normal developer user (the one you use for ADT in Eclipse)
- The system's HTTPS address that opens `/sap/bc/adt/discovery` in the browser

| Check | Where | Why |
|---|---|---|
| ADT services active | SICF → `/sap/bc/adt` | CoreScope reads source and objects through ADT (GET only) |
| Data Preview allowed | Data Preview works for you in Eclipse | Monitors and lookups use read-only SELECTs |
| Logged on in Chrome | Open the system address once | CoreScope uses your browser session; no password is stored |

Nothing is installed in SAP. To try CoreScope first, the built-in **Demo system** works without any connection.

## Step 1 – Add CoreScope from the Chrome Web Store
1. Open [chromewebstore.google.com](https://chromewebstore.google.com) and search **CoreScope ABAP** – ①.
2. Open **CoreScope – Developer Tools for ABAP and SAP S/4HANA®** – ②.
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
1. Settings → **Code check & team rules** → pick your **ABAP release** – ①.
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

Once enabled, reference patterns in the Script Library, RAP & CDS and Function Library show **✨ Review with the AI Plugin**, and the Code Assistant offers **also ask the AI Plugin**.

## Step 8 – Share settings with the team
1. Settings → **Share with the team** → **Export team rules, library, parameter tags** – ①.
2. Colleagues load the file with **Choose File** – ②.
3. Click **Save settings** – ③.

The file holds no system data and no credentials.

![Share with the team](images/config/08_share.png)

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
