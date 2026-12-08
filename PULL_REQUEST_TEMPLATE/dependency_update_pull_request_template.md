**The ask:** [What you want from the reviewer: approve the update, check one part closely (name it in plain words), or "for information only; safe to skim".]

## Overview

| Dependency Name | Old Version | New Version | Release Notes URL |
|-----------------|-------------|-------------|-------------------|
| ExampleLib      | 1.2.3       | 1.4.0       | [1.3.0 release notes](example.com/whats_new_130), [1.4.0 release notes](example.com/whats_new_140)|


## Description

**Code Changes Made**
- What minor code changes were necessary to make the updated dependencies work.
- NOTE: Any non-trivial changes must be done in a separate PR
- NOTE: Most changes made by SGCommon are non-trivial and must be done in a separate PR, this includes localization changes.

**Future Changes Needed**:
- What code changes will be necessary to make in the future and why.  Create and link shortcut stories as needed.

**Potential Risks**
- Highlight any potential risks this update might introduce.

**Dependencies Removed**
- Often the code using a dependency is removed, but the dependency is forgotten to be removed from the bundle. Double check if any can be removed.

## Verification

[Anything skipped or failing first, manual or automated. Then each build and check you ran on the new versions that CI does not run, with its result. Confirm that no temporary test or debug code is left and that the change adds no new linter warnings.]

Review: [What review the code got before this PR: who reviewed it, or the /code-review run (tier, rounds, model, head commit). List any findings left open, each with the reason.]

Effort: [Optional: the agent and human effort behind the PR, when a tool measured it. When work happens after the PR opens (review fixes, later changes), give it as a second part, apart from the work before, and update the line after each push. Delete this line otherwise.]
