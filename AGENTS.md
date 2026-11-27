# A Conta site — Agent instructions

The public website and waitlist for A Conta, a personal and household finance app for Brazil (product repository: `FilipeOliveira94/aconta`, private). This repository is **public**: everything committed here is visible to anyone.

## 1. Scope and source of truth

- Issues are Track W in the product repository's `ROADMAP.md` (W-01 landing page and waitlist, W-02 legal pages and FAQ, W-03 blog and SEO, W-04 analytics with consent). Scope, acceptance and ratings live there; read the Track W section and the product's `context.md` §1, §2 and §10 before planning.
- Decisions: the product repository's `DECISIONS.md`. Hosting is Cloudflare Pages (DP-13, 2026-11-27). Brand name and domain are still open (DP-10): "A Conta" is the working name.
- The site deploys on its own schedule, independent of the app's releases.

## 2. Language

- Code, identifiers, comments, docs, commits, PR titles and descriptions and agent files are in English.
- Site content is in pt-BR. An `en` version is optional and comes later.
- Filipe may write in Portuguese; reply in English.

## 3. Stack and commands

Not chosen yet. The W-01 plan proposes the static site tool and the waitlist storage; a new dependency or service needs Filipe's OK. Record the commands here once they exist.

## 4. Hard rules (breaking any one = reject the change)

1. **No invented facts.** Prices, laws, regulation and claims about competitors cite a source or are marked `[TO VERIFY]`. The target price comes from the product's `context.md` §1.
2. **No real personal data in the repository**: no waitlist e-mails, interview notes (W-05), fixtures with real people, or logs. Use obviously synthetic examples.
3. **Waitlist collects an e-mail only**, with a stated purpose and an interim privacy notice; no financial data, ever. Stored e-mails never reach logs, analytics or the repository.
4. **No analytics or third-party tracking without consent** (W-04), and none before W-04 is delivered.
5. **Secrets never committed.** The Cloudflare deploy token lives only in the CI secret store or Filipe's machine.
6. **Not financial or legal advice.** Legal text (privacy notice, terms) is drafted for Filipe, marked for a lawyer's review, and published only with his approval.

## 5. Git

- One issue per PR, on a feature branch from an up-to-date `main`: `<type>/<issue-id>-<slug>` (e.g. `feat/W-01-landing-waitlist`). Conventional Commits in English, referencing the issue ID.
- Agents push only the issue branch and open the PR. Filipe reviews and merges; GitHub deletes merged branches automatically. No agent merges, pushes `main`, creates tags or deploys to production.
- Single exception: the initial structure commit was made on `main`.

### Agent workflow

Language, size and risk, review gates and model policy: `~/.agents/claude/workflow.md` (repo `FilipeOliveira94/agent-config`).

- **Profile:** reviewed
- **Language:** English for everything; site content in pt-BR (an `en` version optional, later)
- **Hi risk here:** any published word (prices, legal text, claims about competitors), waitlist e-mail handling (personal data under LGPD), analytics and consent, the Cloudflare Pages deploy and its token
- **Extra reviewers:** `privacy-auditor` from `.claude/agents/`, for the waitlist, forms, storage of e-mails, analytics, cookies and legal pages. The global `code-reviewer` also reports on `.claude/review-checklist.md`.
- **Skip review:** none
- **Plan stops:** Hi risk or Lg size; other issues go straight to the PR, with `po-reviewer` on the finished branch when above Sm + Lo
- **Model exceptions:** none
