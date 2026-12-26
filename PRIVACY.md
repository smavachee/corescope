# Privacy Policy – CoreScope

_Effective: on publication in the Chrome Web Store · Applies to the CoreScope Chrome extension, version 1.0.0 and later._

**Short version:** CoreScope has no server. It does not collect, sell or share your data, and it does not track you.

## What CoreScope accesses
- **Your SAP systems** – only the non-production systems (DEV, QAS, PRE) you add in Settings, using your own logged-on SAP session and authorizations. Requests are read-only: ADT GET and Data Preview SELECT. Production systems are blocked.
- **Data shown to you** – ABAP source code, repository and dictionary information, and technical header and status records (for example IDoc status, queue entries, job runs) that you open in CoreScope.
- **Clipboard** – read only when you click "Check clipboard", or "Explain" with an empty box, to analyse code or a dump you copied. Written only when you click a copy button or Open in SAP (the source line, so you can find it in SAP with Ctrl+F).
- **Browser tabs** – Open in SAP and the other SAP links open your SAP system in one browser tab and reuse it. CoreScope remembers only that tab's number for the browser session; it does not read your other tabs.
- **Files you choose or drop** – source files or an abapGit ZIP are read in your browser only. Nothing is uploaded.
- **SAP Community link** – opens a search on community.sap.com in a new tab, only when you click it. The address contains the SAP Note number and the short name of the simplification item (for example MATNR40), never an object name or code.
- **SAP's released-API list (optional)** – only if you click "Download from SAP's repository" in Settings: one GET request to `raw.githubusercontent.com` for a public file. No information about you or your systems is sent.

## Where data is stored
- Settings (systems, team rules, thresholds, quality gate, email recipients, role profile, blocked data sources, optional AI Plugin settings) are stored **only in your browser** (Chrome extension storage). Working data such as source code read for analysis stays in the open CoreScope page.
- The **request log** (time, system, URL and whether a call was allowed – max. 500 entries), the list of **recent and pinned objects** (names only) and the optional **released-API list** are stored only in your browser. You can clear each of them in Settings or on the Overview.
- **Email recipients** (team names and addresses) are stored only in your browser. CoreScope does not send email and connects to no mail server: drafts open in your own mail program or are downloaded as a file, and you decide whether to send them.
- **Blocked data sources:** tables on this list (by default HR, bank, payment and credential tables) are never read, whatever your SAP authorizations allow.
- Nothing is sent to the developer of CoreScope or to any third party. There is no analytics, telemetry, advertising or tracking.

## Optional AI Plugin
The AI Plugin is **disabled by default** and should be enabled only if your organization permits it. If you enable it and enter your own provider details (OpenAI-compatible including SAP AI Core proxies, Azure OpenAI or Anthropic), CoreScope sends **only what you explicitly submit** – your question and the code snippet you are asking about, together with CoreScope's own findings on that snippet – **directly to that provider**, under that provider's terms. CoreScope never sends SAP table data to an AI provider. Before the first request in a session it asks for your consent and shows the endpoint. Since version 1.0.3 a local **privacy check** looks for passwords, API keys, IBANs, email addresses and personnel numbers in what you are about to send (to the AI Plugin, a coding agent or an email draft) and offers to mask them first; the check runs in your browser and stores nothing. Your API key is stored only in your browser.

## Browser permissions
- `storage` – your settings.
- `unlimitedStorage` – room for the optional released-API list in your browser.
- `scripting` – runs a read request inside your open SAP tab when the direct connection cannot use your session (relay).
- `sidePanel` – shows CoreScope next to SAP.
- `clipboardRead` – reads the clipboard only when you click "Check clipboard".
- Host access – optional; requested only for each SAP host you add, for your AI endpoint if you enable the AI Plugin, and for `raw.githubusercontent.com` if you download SAP's released-API list.

## Removing your data
Removing a system in Settings deletes its settings. Uninstalling the extension deletes all data CoreScope stored in your browser.

## Children
CoreScope is a tool for SAP professionals and is not directed at children.

## Changes and contact
Changes to this policy are published in this file and noted in the README version history. Questions: s.mavachee@gmail.com or [GitHub Issues](https://github.com/smavachee/corescope/issues).

<sub>SAP, SAP S/4HANA and ABAP are trademarks or registered trademarks of SAP SE in Germany and other countries. CoreScope is an independent tool, not affiliated with SAP SE.</sub>
