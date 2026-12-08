[Instructions:
- Your reviewer has little context and often decides from this description more than from the diff. Write so they can decide in about a minute: what changes, why, why now, is it worth it, and what could break.
- Use plain words. Keep class, function and file names for **Where to look** and for code blocks in **Verification**.
- Make the title state the outcome, so it makes sense on its own in a list: "fix(billing): stop double-charging renewals", not "fix: update billing service".
- For a stacked PR, start the body with "> Stacked on #<number>. Merge that PR first."
- Delete all instructions inside of [brackets] (keep the `> [!IMPORTANT]` marker when you use the alert) and delete all sections that don’t apply.]

> [!IMPORTANT]
> [Only for a notice the reviewer must see first: a tracking plan change that needs the analytics owner's approval, a breaking change, or an action needed before merge. Delete this alert when there is none.]

## After Merging

[Only when a person must do something by hand after the merge: apply a migration, set a secret or environment variable, change infrastructure, upload a build. Use numbered steps.]

## Description

**The ask:** [What you want from the reviewer: approve the direction, check one part closely (name it in plain words), or "for information only; safe to skim".]

[One plain sentence: what changes, and for whom (users, the system, or the team). Then at most 5 bullets on what is different now, named by behavior, not by file.]

**Risk:** [What could break, who it reaches, and how a problem would show up. If the change is contained, say so in one line. For an app change: a shipped build cannot be rolled back and old versions stay in use for months, so say what users see if it is wrong and whether it still works with the server. Say first if it touches purchases, playback, or saved user data. Name the Statsig gate or experiment that covers it, and its default.]

**Assumptions:** [Name the 1-3 choices you made without a clear answer from the story or the team. Examples: a default value, who counts as a subscriber. A reviewer may want to change these. Delete this line when there are none.]

**Analytics:** [Only when the change touches event tracking: a line, or a table (event, change, reason). Name the existing event you re-use. Delete this line when tracking does not change.]

**Where to look:** [For a large diff: the one or two files that need real attention, and the parts that are safe to skim.]

## Motivation

- **Why:** [The problem, with evidence when there is some: an error count, a support ticket, a cost.]
- **Why now:** [A release, an outage, a deadline, a dependency, or "routine".]
- **Worth it:** [What it costs (time, risk, money, more to maintain) against what it gives.]
- **Options considered:** [The 1-2 real alternatives and why this one won, or "no other option was considered".]
- **Out of scope:** [What this PR does not do, when a reviewer would expect it.]

## Context

[Every link in one place: the Shortcut story, Notion pages, Bugsnag errors, Figma, the plan, the QA report, related PRs, and linked submodule PRs.]

Shortcut:

Notion:

Bugsnag:

## Verification

[How you know the change works, beyond CI.
- List anything skipped or failing first, manual or automated.
- Then list each check CI does not run, with its result. Examples: a QA run, a device or simulator check with the OS version and accessibility checks, a call against a real service.
- For a behavior change with no screen (an API, a job, a CLI), show before and after: a short request and response, log lines, or command output.
- If the change alters behavior and adds no automated tests, say why.
- Confirm that no temporary test or debug code is left and that the change adds no new linter warnings.]

Review: [What review the code got before this PR: who reviewed it, or the /code-review run (tier, rounds, model, head commit). List any findings left open, each with the reason.]

Effort: [Optional: the agent and human effort behind the PR, when a tool measured it. When work happens after the PR opens (review fixes, later changes), give it as a second part, apart from the work before, and update the line after each push. Delete this line otherwise.]

## Screenshots/Videos

[Required for UI or UX changes: before and after, and a video for interactions.]
