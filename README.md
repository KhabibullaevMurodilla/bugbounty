# Bounty Workflow Dashboard

A single-page, client-side dashboard for organizing manual bug bounty work: programs & scope, a manual testing playbook (checklists by vuln class), a findings log with a built-in CVSS 3.1 severity calculator, and a report-draft generator. Optionally calls the Gemini API (using a key you supply in the browser) to suggest which playbook areas to prioritize for a given program's scope.

<https://khabibullaevmurodilla.github.io/bugbounty/>

**This tool does not scan or exploit anything automatically.** All testing is manual; the playbook and AI assistant only help you plan and stay organized.

## Running it

Just open `index.html` in a browser, or serve the folder with GitHub Pages (see below). Everything is static — no backend, no build step.

## Data & privacy

- All your programs, findings, and playbook progress are stored in **your browser's localStorage** — nothing is sent anywhere except the optional Gemini API call.
- If you set a Gemini API key in the "AI Planning Assistant" box, it is stored **only in localStorage**, never written into these files. **Never commit an API key into this repo.**
- Because GitHub Pages serves static files publicly, do not hardcode any secret into `index.html` — always enter it at runtime in the browser.

## Deploying to GitHub Pages

```bash
# from this folder
git remote add origin https://github.com/khabibullaevmurodilla/bugbounty.git
git branch -M main
git push -u origin main
```

Then on GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main, folder: / (root)**. Your dashboard will be live at `https://khabibullaevmurodilla.github.io/bugbounty/` within a minute or two.
