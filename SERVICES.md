# Services

This file lists every outside service and account the company website needs.
Use it to rebuild the site under company accounts.
It holds no secret values.

Facts marked "observed 2026-11-11" come from public DNS, WHOIS and HTTP checks on that date.
Lines marked "verify:" are not confirmed. Check them before you rely on them.

## Summary

The site is a static Vite + React page. It has no backend, no forms, no analytics and no environment variables.
It depends on these outside services:

| Service | What it does | Account today |
|---|---|---|
| Vercel | Builds and hosts the site. Applies security headers. | Owner's personal Vercel account |
| GoDaddy | Domain registrar and DNS host for `orchestrateholdings.com` | verify: owner's personal GoDaddy account |
| Google Workspace | Receives mail for `inquiries@orchestrateholdings.com` | verify: which Google account administers it |
| GitHub | Source repo `dmethi/orchestrate-inc`, Dependabot, `local-ci` commit statuses | Owner's personal GitHub user |

## Environment variables

None. The code reads no `process.env` or `import.meta.env` values.
`.semgrep.yml` blocks environment reads in `src/`. Vercel needs no environment variables for this project.

## Vercel

What it does: Vercel builds every pushed branch as a preview. It deploys `main` to production.
GitHub Actions are off. Vercel deploys through its GitHub integration, not through a workflow.

Project settings to recreate:

- Framework preset: Vite.
- Install command: `npm install` (default). `npm ci` also works because `package-lock.json` is committed.
- Build command: `npm run build`.
- Output directory: `dist`.
- Node.js version: 20.19 or newer (`engines` in `package.json`). verify: the version set in the current project.
- Root directory: repo root.
- Production branch: `main`.
- Git connection: GitHub repo for this site.
- Environment variables: none.

Settings in the repo:

- `vercel.json` sets the response headers: Content-Security-Policy, Referrer-Policy, Permissions-Policy, X-Content-Type-Options and X-Frame-Options.
  If you move to another host, copy these headers exactly.
- `npm run check:deployed-headers` checks these headers on `https://orchestrate-inc.vercel.app`.

Observed 2026-11-11:

- The current Vercel project URL is `orchestrate-inc.vercel.app`.
- The project is under the owner's personal Vercel scope `dhruvs-projects-0b934b4b`.
- `https://orchestrateholdings.com` returns a 307 redirect to `https://www.orchestrateholdings.com/`.
- `www.orchestrateholdings.com` is the primary domain. It returns 200 from Vercel.

Domains in the Vercel project:

- `www.orchestrateholdings.com`: primary production domain.
- `orchestrateholdings.com`: redirects to `www`.
- verify: other domains or aliases on the project. Check them in the Vercel dashboard before shutdown.

Not used: Vercel Web Analytics, Speed Insights, functions, storage, cron jobs. verify: Web Analytics is off in the dashboard. The CSP (`connect-src 'self'`) would block its script.

## Domain and DNS: orchestrateholdings.com

Registrar (observed 2026-11-11 in WHOIS): GoDaddy.com, LLC.

- Created: 2026-03-09.
- Expires: 2031-03-09.
- Nameservers: `ns23.domaincontrol.com`, `ns24.domaincontrol.com` (GoDaddy DNS).
- verify: auto-renew setting, account owner, and registrant contact. Transfer the domain to a company GoDaddy account, or move it to a company registrar.

DNS records (observed 2026-11-11):

| Name | Type | Value | Purpose |
|---|---|---|---|
| `@` | A | `216.198.79.1` | Vercel apex IP |
| `www` | CNAME | a project-specific `*.vercel-dns-017.com` host | Vercel |
| `@` | MX | `1 smtp.google.com` | Google Workspace mail |
| `@` | TXT | `google-site-verification=...` | Google domain verification |
| `google._domainkey` | TXT | DKIM public key (`v=DKIM1; k=rsa; ...`) | Google Workspace DKIM |
| `_dmarc` | TXT | `v=DMARC1; p=quarantine; ...; rua=mailto:dmarc_rua@onsecureserver.net` | DMARC policy. Reports go to a GoDaddy address. |

Notes:

- The Vercel A and CNAME values can change. When you add the domain to the new Vercel project, use the values that Vercel shows.
- The `www` CNAME target is specific to the current project. A new project gets a new target.
- No SPF record was found. verify: add `v=spf1 include:_spf.google.com ~all` if Google Workspace sends mail for this domain. Without SPF, the DMARC `p=quarantine` policy can send outgoing mail to spam.
- The DMARC `rua` address belongs to GoDaddy. verify: change it to a company mailbox if you want the reports.

## Email: inquiries@orchestrateholdings.com

The site has no contact form. It shows `mailto:inquiries@orchestrateholdings.com` links in `src/App.tsx`.
MX points to Google, so Google Workspace receives this mail.

- verify: whether `inquiries@` is a user, an alias, or a group, and who receives it.
- verify: which account is the Workspace super admin. Add a company admin before the owner's access ends.
- Changing the contact address needs founder approval (see `README.md`).

## Forms, analytics, fonts and email providers

None in the site.

- No forms. The CSP sets `form-action 'self'`.
- No analytics or tracking scripts. The CSP sets `script-src 'self'` and `connect-src 'self'`.
- No web fonts. The site uses system font stacks. `scripts/check-security-config.mjs` fails if a font service appears.
- No email-sending provider. Mail is only received through Google Workspace.

## GitHub and local CI

- Repo: `dmethi/orchestrate-inc` (public). Transfer it to the company GitHub organization.
- Dependabot: `.github/dependabot.yml` opens weekly npm and GitHub Actions update PRs.
- CI runs on a local machine with `scripts/ci-local.sh`, not in GitHub Actions.
  It needs `gh` (logged in with write access to post commit statuses), `gitleaks`, `semgrep`, `osv-scanner` and Node.
- `scripts/merge-pr.sh` merges a PR only when the `local-ci` commit status passed on its head.
- After the transfer, reconnect the Vercel GitHub app to the new repo owner.

## Bring-up checklist

1. Transfer the GitHub repo to the company organization.
2. Create a Vercel team under a company account.
3. In that team, import the repo. Use the project settings above. Add no environment variables.
4. Deploy. Open the `*.vercel.app` URL. Run `node scripts/check-deployed-headers.mjs https://<new-project>.vercel.app`.
5. Update `check:deployed-headers` in `package.json` if the `*.vercel.app` name changed.
6. Move the domain into a company registrar account (GoDaddy account change or registrar transfer).
7. Remove `orchestrateholdings.com` and `www.orchestrateholdings.com` from the old Vercel project. Add them to the new one. Set `www` as primary and redirect the apex to `www`.
8. Update the A and CNAME records to the values the new Vercel project shows. Keep the MX, DKIM, DMARC and site-verification records.
9. Wait for Vercel to verify the domain and issue TLS certificates. Load `https://www.orchestrateholdings.com` and `https://orchestrateholdings.com`.
10. Confirm Google Workspace has a company super admin and that mail to `inquiries@` arrives.
11. Install the local CI tools on the new CI machine. Run `scripts/ci-local.sh --full` once.
12. Delete the old Vercel project after the new one serves the domain.

## Owner-specific values to change

- Vercel scope `dhruvs-projects-0b934b4b` and project URL `orchestrate-inc.vercel.app`. Also in `package.json` (`check:deployed-headers`).
- GitHub owner `dmethi`. Also in `scripts/ci-local.sh` (`repo="dmethi/orchestrate-inc"`).
- GoDaddy account that holds `orchestrateholdings.com`. verify: account owner.
- Google Workspace admin account for `orchestrateholdings.com`. verify: account owner.
- `www` CNAME target: specific to the current Vercel project.
- `docs/AGENTS.md` refers to `../../shared-agent-config/portfolio/STUDIO_LINEAR.md`. This is a file in the owner's local workspace, not in this repo.
- "Studio Linear" (in `README.md`, `ROADMAP.md`, `docs/AGENTS.md`) is the owner's Linear workspace. verify: move open site issues to a company tracker.
- `scripts/ci-local.sh` and `docs/AGENTS.md` say CI runs on "the Mac Studio". This is the owner's machine.
