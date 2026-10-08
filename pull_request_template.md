<!--
Title: conventional commit — `type(scope): what changes, in plain words`
  e.g. `fix(evals): give the query-bound judges the actual question`

Write for the person reading this during an incident six months from now:
they have the diff but not your context. Delete a section only where the
comment says it is optional AND it does not apply. Length should track risk,
not effort — a 10-line fix gets a short description.

The description is part of the merge record. If the diff changes after review
(force-push, scope cut, new default), update this to match before merging.

Full guidance: engineering-handbook → docs/engineering/pull-request-process.md
-->

Closes #

<!-- Also link anything this depends on, unblocks, or follows up:
     "Depends on #N (must be deployed first)", "Unblocks #N", "Follow-up to #N". -->

## Summary

<!-- 1–3 sentences: what is different after this merges, and for whom
     (a user, an agent behaviour, an operator, CI). Not a list of files. -->

## Why

<!-- The problem, with evidence: the trace / run ID / issue / numbers that
     show it. If you say "broken", say how you know. -->

## What changed

<!-- Bullets grouped by area. Call out decisions a reviewer should check,
     drive-by fixes, and doc updates. Anything not mentioned here should not
     be in the diff. -->

-

## Alternatives considered

<!-- OPTIONAL — include for any non-obvious design choice. For each rejected
     option: what it was and why it lost. This stops the decision being
     re-litigated in review, and stops it being "simplified" back later. -->

## Risk & rollout

<!-- Required. If this is pure code with a safe revert, say so in one line:
     "No config, schema or deploy-order dependencies; revert is safe."
     Otherwise cover what applies:
       - Blast radius: which users / services / paths can this affect?
       - Security: auth, data handling, secrets, new external calls.
       - Deploy order: must anything ship before or after this (another
         repo, a migration, an infra change)?
       - Config: new env vars, secrets (in every environment?), feature
         flags and their defaults, migrations.
       - Rollback: is a revert enough, or does it leave data/state behind?
       - What to watch after deploy (log event, dashboard, alert). -->

## Verification

<!-- Required. What you ran and what it showed — commands with results, not
     "tested locally":
       - Tests added/changed, and whether they FAIL without the fix.
       - Manual / live checks (environment, trace or run link).
       - What you did NOT verify, and why. Saying so is expected; leaving it
         out makes the reviewer assume it was covered. -->

## Screenshots

<!-- OPTIONAL — UI changes only: before / after. -->

## Out of scope

<!-- OPTIONAL — what this deliberately does not do, with follow-up issue links,
     so the gap is recorded rather than rediscovered. -->

---

- [ ] Linked to an issue, and the description matches the final diff
- [ ] Docs updated where this changes a pattern, contract or gotcha
- [ ] Rebased on the default branch, no merge commits
