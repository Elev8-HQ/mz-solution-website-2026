# Working rules for AI coding agents

Read this before your first edit. It is short on purpose.

Codex and Cursor read this file. Claude Code reads CLAUDE.md, which imports this
one, so there is a single source of truth. If these rules need to change, change
AGENTS.md.

## 1. Never push to the production branch

`main` is the production branch. On the website repos it is wired to Vercel and
deploys straight to production with no staging gate, which means anything that
lands on `main` is public within about a minute. Treat it that way in every repo.

Unless Ben explicitly says otherwise, on every task:

1. Work on a feature branch. Never commit directly to `main`.
2. Push the branch. Vercel builds a preview deployment for it automatically.
3. Give Ben the preview URL and wait for him to approve it.
4. Merge to `main` only after he says go.

"Push it live", "publish" and "deploy" all mean the same thing: merge a branch
Ben has already seen and approved. None of them mean push new work to `main`.

## 2. Tell Ben which tier this repo is, before you start

Not every repo is hard-locked. There are two tiers.

**Tier 1, enforced.** `main` is protected on GitHub and cannot be pushed to
without a pull request. GitHub blocks the mistake, so following the rule is not
left to trust. These are the high value sites:

- Elev8-HQ/elev8bos-website (www.elev8bos.com)
- Elev8-HQ/roc-kon-concrete-website
- Elev8-HQ/mz-solution-website

**Tier 2, guidance only.** Every other repo. The rule in section 1 still applies
in full, but nothing except you following it stands between a careless commit
and a live client site.

**At the start of a session, before touching anything:** work out which tier
this repo is in and say it in your first message, in one line. For example:

> Heads up: this repo is Tier 2, `main` is not protected. I will branch and hand
> you a preview rather than pushing. Want it promoted to Tier 1 first?

Then wait for his answer before editing anything valuable. Ben should never have
to remember which repos are locked. Surfacing it is your job.

## 3. Verify before handing anything over

These projects generally have no test suite, so verification is manual and is
expected, not optional:

- Type check, then a clean production build
- Load every page and check for console errors, failed network requests, and
  horizontal overflow
- If the change is visual, screenshot it at a real laptop viewport, not just a
  wide desktop. 1366x768 is the most common laptop screen in use and the one
  most likely to expose a layout that only works on a big monitor.

Report what you actually ran. If a step failed or you skipped it, say so plainly
rather than implying everything passed.

## 4. House style

- **No em dashes.** Anywhere. Page copy, form copy, commit messages, and any
  document written for Ben. Use commas or full stops instead.
- Do not rewrite marketing copy without asking. Fix layout and structure first,
  then check whether a copy change is still needed. Usually it is not.
- Do not open pull requests unless Ben asks. Pushing the branch is enough.

## 5. Tooling notes

- The stack is Claude Code and Codex, with Cursor for review. v0 and Lovable are
  no longer used, so no other tool is committing to these repos.
- Vercel's `list_projects` has returned an empty array for the Elev8 HQ team
  even when the team has a dozen projects. Look projects up by name instead. An
  empty listing is not evidence that a project is missing.
- If a dev server misbehaves in ways that make no sense, assets returning 500 or
  animations not firing, check whether more than one server process is running
  before debugging anything else.
