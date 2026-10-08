# Org-wide GitHub defaults

Default PR and issue templates for every repository in this organization that
does not define its own.

| File | Used for |
|---|---|
| `pull_request_template.md` | Pre-fills every new pull request |
| `.github/ISSUE_TEMPLATE/bug.md` | "Bug report" — something behaves wrongly (sets issue type **Bug**) |
| `.github/ISSUE_TEMPLATE/change.md` | "Change" — a feature, improvement, chore or bump (sets issue type **Task**) |

The reasoning behind each section, and examples, live in the engineering
handbook (`docs/engineering/pull-request-process.md` and
`docs/engineering/issue-writing.md`).

## ⚠️ This repository is public

GitHub only applies org-wide defaults from a **public** `.github` repository,
so anyone on the internet can read everything here. Keep it to generic
templates: no client or account names, internal URLs, hostnames, secrets,
or examples taken from real incidents.

## How the defaults apply

- A repo with its own `pull_request_template.md` keeps using that one.
- A repo with **any** valid file in its own `.github/ISSUE_TEMPLATE/` uses
  only its own issue templates — none of these apply there. To adopt them,
  copy `bug.md` and `change.md` into that folder or remove the local ones.
- Blank issues stay allowed, so automated issue creation through the API is
  unaffected.
