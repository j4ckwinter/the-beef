# jackwinter on this Mac

[jackwinter](https://github.com/j4ckwinter/jackwinter) is Jack's planned minimal portfolio. It is meant to replace [Winterbot](winterbot.md) as his main site, with a single page in the style of [maxkatz.me](https://maxkatz.me/). Its checkout is `../jackwinter`, relative to this repository's root. This page describes the Mac.

The project owns its own facts. Read its [contributor instructions](../../jackwinter/AGENTS.md) and [README](../../jackwinter/README.md).

## The state of the checkout

Checked on 26 November 2026.

- Jack chose Astro with Tailwind. The page has a header, bio, GitHub activity grid, experience, education, skills and projects. The roles, skills, email, LinkedIn and CV were copied from Winterbot's plain portfolio; the bio and project blurbs are drafts Jack has not reviewed.
- `main` is at `b8ff36d` and level with `origin/main`. Beyond the redesign it has agent pages, latest commits under Activity, theme-coloured company logos, a dark share card, structured data, robots, a sitemap, a 404 page, tile tooltips with a streak and busiest-day line, a clickable timeline with role durations, project versions, linkable headings, a print stylesheet, relative commit dates, a light/dark toggle, a download cv button with its size, a QR code on the printed page, an apple touch icon, a footer date taken from the last commit to `src` or `public` and linked to it (Vercel builds can read the git history; checked 17 November 2026), heading links that copy themselves, a console note, a high-contrast palette, balanced headings, machine-readable role dates, tooltips that stay after a tap, and a KTO case study at `/work/kto` with its own share card, reading time, section links that follow the reader, metrics linked to their sections, published and updated dates, print styles and a glide from its role. GitHub Actions and Vercel passed on the latest release.
- `public/Jack-Winter-CV.pdf` is a copy of `~/Documents/Jack Winter CV.pdf` as of 1 December 2026 (copied in on 5 December 2026, `77195cb`). When Jack updates that file, copy it in again.
- Star counts and contributions are fetched at build time. The activity strip needs a `GITHUB_TOKEN`; without one, or when GitHub fails, the build leaves that data out and warns.

## How it is deployed

Checked on 16 November 2026.

- Jack imported the repository into the Vercel project `jackwinter` from the dashboard. The CLI is not installed on the Mac and the checkout has no `.vercel` folder.
- It is served at [www.jackwinter.xyz](https://www.jackwinter.xyz/); `jackwinter.xyz` redirects there with a 308. GitHub showed a successful `Vercel` status on `18f2071`.
- Vercel holds `GITHUB_TOKEN`, a fine-grained token Jack made with read-only access to public repositories. The live page showed 2,114 contributions, matching GitHub's API that day, and brain-cache's 11 stars. When the token expires, the activity strip disappears until it is replaced.
- Treat a push to `main` as a deploy of the public site. The GitHub data only changes when the site rebuilds. `.github/workflows/rebuild.yml` calls a Vercel deploy hook every morning at 05:00 UTC. The hook is stored as the `VERCEL_DEPLOY_HOOK` repository secret, set on 16 November 2026; a manual run that day succeeded and the live page's ETag changed, confirming a rebuild.

## The reference site

Checked on 16 November 2026 by fetching `https://maxkatz.me/`.

- One page: a header with name, title and icon links (X, GitHub, LinkedIn, email, résumé PDF); a casual lowercase bio with "Book a call" and message buttons; a yearly activity strip; Experience; Skills grouped by area; Projects with GitHub star counts. Experience and Skills have "See more" toggles.
- Its response headers report `Server: Vercel` and `x-powered-by: Next.js`. The HTML loads `_next` assets and references Geist and Tailwind-style classes.

- A weekly link check (`.github/workflows/links.yml`) passed on 16 November 2026. npmjs.com and LinkedIn refuse automated checkers, so npm links are checked through the registry and LinkedIn's 999 status counts as a pass.
- Vercel Web Analytics was enabled on 16 November 2026. The insights route only appeared after a new deployment, so after toggling analytics, trigger one (the rebuild workflow is enough).
- `vercel.json` redirects Winter Town's old paths (`/portfolio` and `/places/*`, both to the home page); `/work/kto` is now a real page on this site. `winterbyte.vercel.app` now answers with a 308 to `www.jackwinter.xyz`, keeping the path, so old Winter Town links reach these redirects: on 17 November 2026 `/portfolio` landed on the home page, `/work/kto` on the case study, and, from `f40d05c`, `/places/kto` on the home page.

## How it relates to the other projects

- It has taken over from Winterbot as the front door, and no longer lists Winterbot as a project. `winterbyte.vercel.app` redirects here (checked 17 November 2026).
- It presents `brain-cache`, Pancake Stack, Pancake Stack Evals, Elvis, [mezzala](mezzala.md), added on 25 November 2026 (`dd0a6bd`), and [agentcanuse](agentcanuse.md), added on 26 November 2026 (`b8ff36d`). Pancake UI was replaced by the evaluator on 21 November 2026 (`12d3c68`). Their links live in `src/content/projects.ts`. Since 22 November 2026 the site labels the two Pancake Stack projects with their repository names, `pancake-stack` and `pancake-stack-evals` (`0d6d94a`), and Activity's project column is wide enough to keep the longer one on one line (`68ffb1c`).
- agentcanuse is the only project linked to its own site, `agentcanuse.com`, rather than npm or GitHub; its version comes from npm. Its nightly survey commits `data: record survey run`, so Activity passes over `data` commits as it does chores, docs and CI (`3564fec`). On 26 November 2026 the live page showed it at v0.1.2, and GitHub Actions and Vercel passed on `b8ff36d`.
