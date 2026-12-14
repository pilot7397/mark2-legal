# Mark Legal Pages

Static HTML pages for the Mark Discord bot. This repository contains only public legal-information pages, not the bot source code or runtime data.

## Pages

- `/` — legal information landing page
- `/privacy/` — Privacy Policy
- `/terms/` — Terms of Service

## Publication status

These pages are a technical draft based on the reviewed Mark-2 implementation. **Do not enable GitHub Pages or submit these URLs to Discord until every placeholder is replaced and the operator has checked that the descriptions still match the live bot.**

Replace every instance of:

- `[INSERT OPERATOR'S LEGAL OR PUBLIC NAME]`
- `[INSERT A MONITORED CONTACT EMAIL]`

Use an operator name and email address that are accurate and monitored. The policy pages are not legal advice or confirmation that Mark complies with Discord or provider policies. Re-check the disclosures whenever Mark's code, providers, memory behaviour, retention or deletion process changes.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/(root)`, then save.
4. Wait for the Pages deployment to complete, then use **Visit site** on the Pages settings page.

Expected project-site URLs:

- https://pilot7397.github.io/mark2-legal/
- https://pilot7397.github.io/mark2-legal/privacy/
- https://pilot7397.github.io/mark2-legal/terms/

Relative links are used so navigation works under the GitHub project-site path.

## Optional custom domain

You can later attach a domain such as `legal.shahaang.fyi` in **Settings → Pages → Custom domain**. Follow the exact DNS instructions shown by GitHub for the domain, then enable HTTPS when available. Do not assume the domain is live until GitHub reports it as configured and the pages load over HTTPS.

## Keep the repository safe

Do not add Mark's bot source archive, `.mark.env`, Discord bot token, Gemini API key, live conversation history, user profiles, `usrdata`, or other runtime JSON files to this repository. GitHub Pages sites are publicly accessible on the internet. This repository should contain only the intended public website files.
