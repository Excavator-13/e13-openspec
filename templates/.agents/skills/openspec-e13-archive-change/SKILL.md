---
name: openspec-e13-archive-change
description: Archive an OpenSpec change after a current independent e13 verification PASS. Use when the user wants to finalize and archive a verified implementation.
allowed-tools: Bash(openspec:*)
license: MIT
compatibility: Requires openspec CLI.
metadata:
  author: openspec
  modifiedBy: e13
  version: "1.0"
  generatedBy: "1.13.0"
---

Archive a completed change in the experimental workflow.

**Verification gate**: Before syncing main specs or moving the change, require a current `PASS` from `openspec-e13-verify-change` in `<changeRoot>/verification.md`. Task checkboxes and apply/repair checks cannot substitute for that verdict. The gate's basis covers the implementation and this change's own artifacts; main specs are outside it, so the sync performed below does not by itself require re-verification — step 4 validates that merge instead. This is a skill-level gate; direct CLI archive commands do not enforce it.

**Store selection:** If the user names a store (a store is a standalone OpenSpec repo registered on this machine) or the work lives in one, run `openspec store list --json` to discover registered store ids, then pass `--store <id>` on the commands that read or write specs and changes (`new change`, `status`, `instructions`, `list`, `show`, `validate`, `archive`, `doctor`, `context`, `schemas`, `view`). Once selected, treat `--store <id>` as sticky for the rest of the workflow. Every unscoped example of those commands below is shorthand: before running it, append the flag. For example, run `openspec status --change "<name>" --json --store "<id>"`, not the unscoped form shown below. Other commands do not take the flag. Hints printed by commands already carry the flag; keep it on follow-ups. Without a store, commands act on the nearest local `openspec/` root.

`<capability-path>` is the spec directory relative to `specs/` (for example, `user-auth` or `identity/user-auth`). Preserve the full path from each delta spec when resolving its main spec.

**Input**: Optionally specify a change name. If omitted, check if it can be inferred from conversation context. If vague or ambiguous you MUST prompt for available changes.

**Steps**

1. **Select the change**

   If a name is provided, use it. Otherwise:
   - Infer from conversation context if the user mentioned a change
   - Auto-select if only one active change exists
   - If ambiguous, run `openspec list --json` to get available changes and ask the user to select one

   When prompting, show only active changes (not already archived).
   Include the schema used for each change if available.

   Always announce: "Using change: <name>" and how to override (e.g., `/openspec-e13-archive-change <other>`).

   **Load current archive inputs before the existing archive checks:**

   After resolving the selected change and planning root, run:
   ```bash
   openspec instructions archive --change "<name>" --json
   ```
   Keep the same selected-root flags on this command. This lookup is advisory and
   optional: it only supplies extra prompt inputs, so its failure must never itself block archiving.
   If it exits non-zero or returns invalid JSON — for example on an older CLI that
   does not support this command yet — continue the archive workflow with no
   context and no operation guidance. Do not report an error and do not stop.

   A successful response may omit both optional fields. Treat `context` as a
   required prompt-level input: read and consider it, and apply relevant project
   facts, conventions, and constraints. Treat `operationGuidance` as optional
   additive advice: read and consider every entry, and follow entries that are
   applicable and compatible with the built-in archive workflow.

   Keep both fields separate from built-in steps, explicit user choices, resolved
   paths, CLI checks, and command contracts. If context conflicts with one of those
   controlling inputs, report the conflict and preserve the controlling value. If
   guidance is inapplicable or conflicts with a controlling input, do not follow it
   and explain why. Do not infer replacement paths, skipped prompts, or flags from
   either field, and do not copy their text verbatim into specs, change artifacts,
   or archive summaries unless the user separately asks for it. These are
   prompt-level behavior contracts, not enforceable checks.

2. **Check artifact completion status**

   Run `openspec status --change "<name>" --json` to check artifact completion.

   Parse the JSON to understand:
   - `schemaName`: The workflow being used
   - `planningHome`, `changeRoot`, `artifactPaths`, and `actionContext`: path and scope context
   - `artifacts`: List of artifacts with their status (`done`, `skipped`, or other)

   **Require current independent verification before proceeding:**
   - Read `<changeRoot>/verification.md` using the resolved path. Require that it identifies this change, records `Verdict: PASS`, and has no unresolved findings (`pending`, `addressed-awaiting-verification`, or `blocked`).
   - Re-capture with the verify skill's `scripts/verification_snapshot.py` using the same absolute `--root` values and `--exclude` patterns recorded in `verification-state.json` (implementation root(s) plus `<changeRoot>`), writing to a temporary file, then `compare` it with the saved state (exit 0: identical; 1: changed; 2: error). Also require that the saved state's SHA-256 matches the report. Do not overwrite the saved state. Incremental verification may supply the required `PASS` when all mandatory coverage has current or still-valid prior independent evidence.
   - The basis deliberately excludes `<planningHome.root>/openspec/specs/`: main specs are the merge target of the sync, not this change's acceptance authority, so a main-spec sync performed before archive (by `openspec-sync-specs` or an earlier archive attempt) does not invalidate the `PASS`. Edits to implementation code or to this change's own artifacts do. Unrelated work outside the recorded roots does not invalidate a report.
   - A report whose recorded basis still covers the main specs predates the change-directory basis. If its comparison is clean, accept it; if it shows only main-spec files, verify once more under the current basis instead of guessing that the sync produced them.
   - If the report is missing, belongs to another change/project, is not `PASS`, lacks a reproducible basis, compares as changed, or cannot be compared, stop before any main-spec writes or archive move. Explain what is missing and direct the user to `$openspec-e13-verify-change <name>` (Codex) or `/openspec-e13-verify-change <name>` (other agents). Pending implementation findings can first go through `openspec-e13-fix-change`.
   - Never rewrite the report, infer `PASS` from task completion, or treat confirmation of an incomplete-artifact/task warning as satisfying this gate.

   **If any artifacts are neither `done` nor `skipped`** (skipped artifacts satisfy the requirement - the change declares skip_specs):
   - Display warning listing incomplete artifacts
   - Ask the user to confirm they want to proceed
   - Proceed if user confirms

3. **Check task completion status**

   Read the tasks file (typically `tasks.md`) to check for incomplete tasks.

   Count tasks marked with `- [ ]` (incomplete) vs `- [x]` (complete).

   **If incomplete tasks found:**
   - Display warning showing count of incomplete tasks
   - Ask the user to confirm they want to proceed
   - Proceed if user confirms

   **If no tasks file exists:** Proceed without task-related warning.

4. **Assess delta spec sync state**

   Use `artifactPaths.specs.existingOutputPaths` from status JSON as the only
   delta-spec source. If the `specs` entry is missing or
   `existingOutputPaths` is empty, proceed without a sync prompt and do not infer
   delta specs from other artifacts.

   **If delta specs exist:**
   - Compare each delta spec with its corresponding main spec at `<planningHome.root>/openspec/specs/<capability-path>/spec.md` (use the store-aware `planningHome.root` from step 2, not a hardcoded repo path)
   - Determine what changes would be applied (adds, modifications, removals, renames)
   - Show a combined summary before prompting

   **Prompt options:**
   - If changes needed: "Sync now (recommended)", "Archive without syncing"
   - If already synced: "Archive now", "Sync anyway", "Cancel"

   Route on the answer:
   - "Cancel" — stop, do not archive
   - "Archive without syncing" or "Archive now" — proceed to archive
   - "Sync now" or "Sync anyway" — sync, then re-check the merge (below)
   - Anything else — ask again rather than archiving

   Before a selected sync writes any main spec, run
   `openspec instructions specs --change "<name>" --json` once with the same
   selected-root flags. Require a zero exit status and valid artifact-instruction
   JSON. If the lookup fails or returns invalid JSON, report the error and stop
   before writing any main spec or moving the change. A valid response with omitted
   `rules` is the no-rules case. Apply returned `rules` only to the content and
   form of main specs produced by this merge; do not use them as archive guidance,
   change CLI behavior, or copy the rule text into any output file.

   Before the sync writes anything, save a baseline of each main spec it will touch (for example `cp` the files to a temporary directory, or record their pre-sync `git diff`). The post-sync review below compares against this baseline, so pre-existing dirty content is not mistaken for sync output.

   Then run the `openspec-sync-specs` workflow inline (agent-driven intelligent merge) for change '<name>', passing the delta spec analysis and the fetched specs-rule snapshot from above, and wait for it to finish. The inline sync must reuse that snapshot without fetching `specs` instructions again. Do not delegate it to a background task — step 5 would move `changeRoot` out from under a sync that is still reading it, leaving the change archived and the main specs never updated. If your agent can only run it by delegation, delegate synchronously and wait for the result.

   Then re-run the comparison from the top of this step against every capability that has a delta spec in `artifactPaths.specs.existingOutputPaths` — not only the ones the sync reports it touched. A successful sync leaves nothing left to apply, so each capability must now read as already synced:
   - ADDED requirements present
   - MODIFIED requirements carrying the scenario and description changes named in the delta, with their other scenarios intact
   - REMOVED requirements gone — and where this sync retired a capability (removed its last requirement, leaving `## Requirements` empty), its main spec deleted rather than left empty; a spec the sync deliberately kept and reported is also a match
   - RENAMED requirements present under the new name and absent under the old one

   Confirm that the sync's own `openspec validate --specs` step passed, and review the post-sync diff of each affected main spec (for example `git diff -- <main spec paths>`, or a copy taken before the sync). Stop if the sync removed or rewrote requirements the delta does not name, dropped scenarios the delta does not mention, or wrote outside `existingOutputPaths`.

   A successful sync writes only main specs, which sit outside the verification basis, so it does not by itself require re-verification. The merge is gated here instead: by this re-comparison, the diff review, and the specs validation.

   If the sync failed, or any capability does not match, report what differs and stop — do not archive. Nothing has moved and `changeRoot` is intact, so the user can fix the mismatch or re-run the sync and start the archive again.

5. **Perform the archive**

   Confirm the verification gate still holds immediately before the move by re-running the recorded capture and comparing it with the saved `verification-state.json`; it must exit 0. The step-4 sync writes only main specs, which are outside the basis, so it must not change that result. If anything in the implementation or in this change's directory changed since verification — including work that ran while the sync was in flight — stop and request re-verification instead of moving `changeRoot`. Preserve `implementation-notes.md`, `verification.md`, and `verification-state.json` when present by moving the entire change directory.

   Create an `archive` directory under `planningHome.changesDir` if it doesn't exist:
   ```bash
   mkdir -p "<planningHome.changesDir>/archive"
   ```

   Generate the target name: use the change name as-is when it already starts with a `YYYY-MM-DD-` prefix; otherwise prepend the current date as `YYYY-MM-DD-<change-name>`. Never stack a second date (same rule as `openspec archive`).

   **Check if target already exists:**
   - If yes: Fail with error, suggest renaming existing archive or using different date
   - If no: Move `changeRoot` to the archive directory

   ```bash
   mv "<changeRoot>" "<planningHome.changesDir>/archive/<target-name>"
   ```

6. **Display summary**

   Show archive completion summary including:
   - Change name
   - Schema that was used
   - Archive location
   - Whether specs were synced (if applicable)
   - Verification verdict and report location in the archive
   - Note about any warnings (incomplete artifacts/tasks)

**Output On Success**

```markdown
## Archive Complete

**Change:** <change-name>
**Schema:** <schema-name>
**Archived to:** the archive path derived from `planningHome.changesDir`/<target-name>/
**Specs:** <"✓ Synced to main specs" only if the step 4 verification passed; otherwise "No delta specs" or "Sync skipped">
**Verification:** PASS (<archive-path>/verification.md)

<"All artifacts complete. All tasks complete." — or, if archived with warnings, list them instead (e.g. "Archived with 2 incomplete tasks")>
```

**Guardrails**
- Announce the selected change; prompt for selection when it is ambiguous
- Use artifact graph (openspec status --json) for completion checking
- A current independent `PASS` is required; incomplete-artifact/task warnings still use the existing confirmation flow after that gate passes
- Main specs are outside the verification basis: a sync that writes them never requires re-verification by itself; validate the merge in step 4 instead
- Preserve .openspec.yaml when moving to archive (it moves with the directory)
- Show clear summary of what happened
- If sync is requested, run the `openspec-sync-specs` workflow inline (agent-driven)
- Never archive while a spec sync is still in flight — run the sync inline and verify the main specs before moving `changeRoot`
- If delta specs exist, always run the sync assessment and show the combined summary before prompting
- Apply relevant runtime context and report conflicts; operation guidance remains advisory
- Consider every guidance entry and explain any inapplicable or conflicting advice
- Preserve upstream CLI checks, resolved paths, prompts, and command contracts in addition to the e13 verification gate
- Artifact rules constrain only the specs being written and are never operation guidance
- Never copy runtime context, operation guidance, or artifact-rule text verbatim into output files
