# NYDI Books Admin — compliance site

Four static pages that satisfy Intuit's production-key requirements for the **private,
internal** "NYDI Books Admin" QuickBooks Online app (DEC-0025). Decoupled from
smilefund.ai / the SmileFund V2 deploy — this stands up on its own.

**PHI-free by design.** No patient names anywhere — only generic data categories. Safe to
host publicly. This folder is intended to become its **own public GitHub repo**, NOT part of
the PHI-fenced `nydi-financials` repo.

## Pages → Intuit dashboard fields

When filling the app's required fields (developer.intuit.com → NYDI Books Admin → Production):

| Intuit field        | URL (after deploy)                              |
|---------------------|-------------------------------------------------|
| Host domain         | `<user>.github.io` (or the subdomain it moves to) |
| Launch / app URL    | `https://<base>/index.html`                     |
| Disconnect URL      | `https://<base>/disconnect.html`                |
| Privacy policy URL  | `https://<base>/privacy.html`                   |
| EULA URL            | `https://<base>/eula.html`                      |

> The OAuth **redirect URI** is a *separate* field and is NOT one of these pages. For the
> Playground token flow it's `https://developer.intuit.com/v2/OAuth2Playground/RedirectUrl`.

## Deploy (GitHub Pages — fastest path)

1. Create a new **public** repo (e.g. `nydi-books-admin-site`).
2. Push these files to its default branch.
3. Repo → Settings → Pages → Source = deploy from branch, root.
4. Pages publishes at `https://<user>.github.io/nydi-books-admin-site/`.
5. Verify all four pages load over HTTPS.

## Migrating to a nydentalimplants.com subdomain later

Editing the host-domain / URL fields in the Intuit dashboard is a 2-minute change and does
**not** break the API connection or tokens (those run off the redirect URI). Switch whenever
convenient.

## Review before publishing

The **privacy.html** and **eula.html** copy is public legal text — Germain reviews and
approves before this goes live. Effective date currently reads **June 28, 2026**.
