# Conxian GitHub Pages — Agent Context

This repository is the public GitHub Pages portfolio index (`conxian.github.io`).
It is not the production Conxian Labs site; that is `Conxian/conxian-labs-site`.

## Non-negotiable remote workflow

The agent workspace is ephemeral. Local commits, untracked files and
`.openhands/` memory do not survive the session; GitHub is the only durable
record.

1. Start from `origin/main`: `git fetch origin`, then branch from the latest
   `origin/main`. This repository has one branch (`main`); there is no `dev` or
   `staged` ladder here.
2. Push every commit immediately. Do not leave local-only work.
3. Open or update a pull request in the same turn. Target `main`. A branch
   without a PR is unfinished work.
4. Re-sync before pushing: fetch `origin/main` and rebase or merge it into your
   branch; the owner merges concurrently.
5. Re-sync after the owner merges: fast-forward local `main` before the next
   task.
6. If the integration token or session expires, use `PERSONAL_ACCESS_TOKEN` for
   git push and REST calls. Do not stop at a local commit.
7. Report only observed evidence: PR URL, exact head SHA, and check results.

The canonical public workflow rule is also in
[`Conxian/conxian-labs-site/AGENTS.md`](https://github.com/Conxian/conxian-labs-site/blob/dev/AGENTS.md).

## Public boundary

This is a public repository. Do not commit secrets, customer records, restricted
financial material, or links to private repositories. Keep the existing
evidence language: no formal certification is held, and valuation figures are
targets, not realized value.
