# Privacy Policy – CoreScope

_Effective: on publication in the Chrome Web Store · Applies to the CoreScope Chrome extension, version 1.0.0 and later._

**Short version:** CoreScope has no server. It does not collect, sell or share your data, and it does not track you.

## What CoreScope accesses
- **Your SAP systems** – only the non-production systems (DEV, QAS, PRE) you add in Settings, using your own logged-on SAP session and authorizations. Requests are read-only: ADT GET and Data Preview SELECT. Production systems are blocked.
- **Data shown to you** – ABAP source code, repository and dictionary information, and technical header and status records (for example IDoc status, queue entries, job runs) that you open in CoreScope.
- **SAP user IDs** – technical results can show the SAP user ID that last changed an object or scheduled a job. User names are masked by default; nothing is stored outside your browser.
- **Clipboard** – only when you click "Check clipboard", to analyse code or a dump you copied.

## Where data is stored
- Settings (systems, team rules, thresholds, optional AI Plugin settings) are stored **only in your browser** (Chrome extension storage). Working data such as source code read for analysis stays in the open CoreScope page.
- Nothing is sent to the developer of CoreScope or to any third party. There is no analytics, telemetry, advertising or tracking.

## Optional AI Plugin
The AI Plugin is **disabled by default** and should be enabled only if your organization permits it. If you enable it and enter your own provider details (OpenAI-compatible including SAP AI Core proxies, Azure OpenAI or Anthropic), CoreScope sends **only what you explicitly submit** – your question and the code snippet you are asking about, together with CoreScope's own findings on that snippet – **directly to that provider**, under that provider's terms. CoreScope never sends SAP table data to an AI provider. Before the first request in a session it asks for your consent and shows the endpoint. Your API key is stored only in your browser.

## Browser permissions
- `storage` – your settings.
- `scripting` – runs a read request inside your open SAP tab when the direct connection cannot use your session (relay).
- `sidePanel` – shows CoreScope next to SAP.
- `clipboardRead` – reads the clipboard only when you click "Check clipboard".
- Host access – optional; requested only for each SAP host you add and for your AI endpoint, if you enable the AI Plugin.

## Removing your data
Removing a system in Settings deletes its settings. Uninstalling the extension deletes all data CoreScope stored in your browser.

## Children
CoreScope is a tool for SAP professionals and is not directed at children.

## Changes and contact
Changes to this policy are published in this file and noted in the README version history. Questions: s.mavachee@gmail.com or [GitHub Issues](https://github.com/smavachee/corescope/issues).

<sub>SAP, SAP S/4HANA and ABAP are trademarks or registered trademarks of SAP SE in Germany and other countries. CoreScope is an independent tool, not affiliated with SAP SE.</sub>
