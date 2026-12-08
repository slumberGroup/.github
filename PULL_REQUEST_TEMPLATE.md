[Instructions:
- Your reviewer has little context and often decides from this description more than from the diff. Write so they can decide in about a minute: what changes, why, why now, is it worth it, and what could break.
- Use plain words. Keep class, function and file names for **Where to look**.
- Delete all instructions inside of [brackets] and delete all sections that don’t apply.]

## After Merging

[Only when a person must do something by hand after the merge: apply a migration, set a secret or environment variable, change infrastructure, upload a build. Use numbered steps.]

## Description

[One plain sentence: what changes, and for whom (users, the system, or the team). Then at most 5 bullets on what is different now, named by behavior, not by file.]

**Risk:** [What could break, who it reaches, and how a problem would show up. If the change is contained, say so in one line.]

**Where to look:** [For a large diff: the one or two files that need real attention, and the parts that are safe to skim.]

## Motivation

- **Why:** [The problem, with evidence when there is some: an error count, a support ticket, a cost.]
- **Why now:** [A release, an outage, a deadline, a dependency, or "routine".]
- **Worth it:** [What it costs (time, risk, money, more to maintain) against what it gives.]
- **Options considered:** [The 1-2 real alternatives and why this one won, or "no other option was considered".]
- **Out of scope:** [What this PR does not do, when a reviewer would expect it.]

## Context

[Every link in one place: the Shortcut story, Notion pages, Bugsnag errors, Figma, related PRs.]

Shortcut:

Notion:

Bugsnag:

## Verification

[How you know the change works, beyond CI. Anything skipped or failing first, manual or automated. Then each check CI does not run, with its result: a QA run, a device or simulator check (with the OS version and the accessibility checks), a call against a real service. If the change alters behavior and adds no automated tests, say why. Confirm that no temporary test or debug code is left and that the change adds no new linter warnings.]

## Screenshots/Videos

[Required for UI or UX changes: before and after, and a video for interactions.]
