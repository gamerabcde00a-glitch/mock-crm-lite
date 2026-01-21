# Mock CRM Lite (Salesforce-style) for Genesys Screen Pop Testing

This tiny static CRM mimics a Salesforce-like layout with navbar, list views, record pages,
related links, and a home/console shell. All navigation uses same-tab relative links so that
when loaded in a Genesys Cloud agent iframe, subsequent clicks stay within the iframe.

## Pages
- `console.html` — shell/console frame with top nav + content area.
- `app.html` — landing page intended to be opened in a **new browser tab** by BR_URLPop.
- `home.html` — app home (also used inside the console frame).
- `accounts.html` — list view of Accounts with links to individual records.
- `account.html` — Account record page with related nav.
- `contacts.html` — list view of Contacts with links to records.
- `contact.html` — Contact record page.
- `search.html` — mock global search results.
- `assets/styles.css` — minimal styling.

## Recommended BR_URLPop
Use the public URL to `app.html`, for example:
`https://<username>.github.io/mock-crm-lite/app.html?ani=${call.Ani}`

## Genesys Cloud note
When BR_URLPop is set in your call/chat/email flow (Architect), the Genesys browser extension
opens the specified page in a new tab at alerting time. If the same site is then displayed
inside the agent UI (iframe), clicks that use relative links will navigate within the iframe,
which reproduces the customer issue you described. See Genesys documentation on `BR_URLPop`.
