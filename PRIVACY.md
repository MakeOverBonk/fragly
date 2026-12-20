# Privacy Policy – Fragly for FACEIT

_Last updated: December 20, 2026_

Fragly for FACEIT ("Fragly") is a Chrome extension that shows player cards, team stats and map insights in FACEIT CS2 match rooms. This policy explains what data Fragly handles.

## What Fragly does not do
- Fragly has **no servers** and **no analytics or tracking**.
- Fragly does **not** collect, sell or share your personal data with the developer or with third parties for advertising or any unrelated purpose.
- Fragly does not read, store or transmit your FACEIT password or access token.

## Data stored on your device
Fragly stores the following **only in your browser's local extension storage**:
- Your Fragly settings (feature toggles, auto-accept delay, etc.).
- Your own FACEIT player ID and nickname, detected from your signed-in session (see below) and kept for one hour.
- Your OpenRouter API key, **only if you enter one** to use the optional AI analysis.
- Cached statistics (for example season ELO, recent performance, KAST and crosshair codes) and temporary rate-limit cooldowns, to avoid repeating requests.

You can delete all of this at any time by removing the extension or clearing its data in Chrome.

## Data Fragly reads and sends
- **FACEIT pages and FACEIT servers.** Fragly reads the match room you have open (player nicknames, IDs, ELO, levels) and requests public statistics for those players from FACEIT (`faceit.com`, `api.faceit.com`) using your own signed-in browser session. These requests go directly from your browser to FACEIT.
- **Your own FACEIT account.** To find your side of the match without asking you to type your nickname, Fragly asks FACEIT who is signed in (the same request FACEIT's own pages make). That response also contains private details such as e-mail, name and birthdate: Fragly reads only your player ID and nickname, keeps them locally for one hour, and never stores or sends anything else from it.
- **OpenRouter (optional).** Only if you turn on AI analysis **and** click the analysis button, Fragly sends the match's statistics to OpenRouter (`openrouter.ai`) using your own API key. Player nicknames are replaced with placeholders (J1, J2, …) before sending. OpenRouter's own terms and privacy policy apply to that request.

Fragly sends nothing else anywhere.

## Permissions
- `storage`: save settings and caches locally.
- `notifications` and `alarms`: show match alerts and check match status while the tab is in the background.
- `clipboardWrite`: copy a crosshair code when you click the crosshair button.
- Access to `faceit.com`, `api.faceit.com` and `openrouter.ai`: the sites described above.

## Automation features
Auto-accept and auto-veto are optional, off by default, and run only inside your browser on FACEIT pages.

## Children
Fragly is not directed at children under 13 and does not knowingly collect their data.

## Changes
If this policy changes, the new version will be published at this same address with an updated date.

## Contact
Questions: **fraglycompanion@gmail.com**

_Fragly is an independent project and is not affiliated with FACEIT._