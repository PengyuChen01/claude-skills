---
name: blindspot-review
description: Recurring blind-spot checklist. Load at the START of every coding task (before writing code) and keep it in mind while writing; run it again before declaring done or opening/updating a PR, and after review comments (Copilot or human). Any language or stack. Also record new lessons here after each review round.
---

# blindspot-review

Load this first on every task, then write code with the checklist in mind (design the gates, tests and permissions to satisfy it up front), and run it again before saying "done". Goal: catch the blind spots that past reviews found.

## Procedure
0. Before writing: skim the checklist and note which items apply to this task (e.g. gate or approval flow, IAM, new variables, duplicated dev/prod blocks); plan the tests for those cases first.
1. Walk the checklist below against the diff. For each item write one line: pass, fix, or n/a.
   Save it as `~/.claude/blindspot/<repo>-<short sha>.md` with a `## Checklist` section (8+ `- <item>: pass|fix|n/a` lines) and a `## Duplicated facts` section (each fact with more than one source, all its sources, and the mismatch test; or "none" and why). A hook blocks `git push`, `gh pr create/edit` and review replies until this file exists for HEAD; a new commit needs a new file.
2. When review comments arrive: before fixing them one by one, group them by category. If a comment matches no category, add a new lesson (see "Adding lessons").
3. After fixing, grep for the same pattern elsewhere (duplicated blocks, sibling files, other modules).

## Checklist

### 0. Any code
- Read and understand every line of the diff: be able to say what each line does and why it's needed. If a line can't be explained, it doesn't belong.
- Test the normal case, the empty/none case, the error case, and the large/many case, not only the case you were fixing.
- Re-read the diff as a reviewer: unused code left behind, docs/comments that no longer match, tests that only restate the implementation.
- Comments that claim coverage ("covers every X role") must be checked against the real names/defaults (grep the variable defaults); otherwise state only the actual rule (e.g. the ARN pattern) and the naming requirement.
- Comments that reference repository files must point to a path that exists on the target branch; verify the exact path against the tree and grep it after file moves or consolidation.
- Comments that say what another component does with a value ("downstream X derives Y from it") must be traced end to end: confirm the value actually reaches that component. Otherwise say only what this code does with it.
- When two inputs carry the same fact (an ID that embeds a name, plus that name as its own field), check that they agree, and test with an exact-mismatch and a prefix-only value. Callers that build them separately will drift.
- When you drop or stop using an input in one step (e.g. "derive the version from the path instead"), list every other place the same fact still enters, including old code outside the diff. Either wire them to one source or delete the extra input; a passing test with matching values proves nothing.
- Parsing an ID out of a path/URI: split it by structure (`urlparse`, path segments) and whitelist the producer's exact format (find where it's generated); don't regex the whole string. Before the first fix, write a table of inputs (with/without trailing slash, file vs prefix, sibling dirs like `_job_runs/`, sibling prefixes, empty) and run it through every parser of that value; a test path outside the prefix doesn't cover false positives. Patching one review case at a time makes the next reviewer find the next case.
- Docs that tell an operator which inputs to use: check each listed option against what the code path actually supports; "matches the format" is not "works here".
- When moving or inserting lines, keep each comment directly above the line it describes; re-read the neighbours of every edited hunk.
- Shell with `set -o pipefail`: `producer | grep -q` (or `| head`) can fail when the reader exits early and the producer gets SIGPIPE (141), giving random false negatives on large output. Capture first (`out=$(cmd)`), then `grep -q <<<"$out"`; test with a large stubbed output.

### 0.5 Readability (Google code review: "can a reader understand it quickly?")
- Can a teammate who has never seen it understand each new function in one read, without jumping to another definition? If not, simplify before sending.
- No anonymous nested tuples (`name, (a, b, c) = x`) or `tuple[str, tuple[str, str, str]]` types: use a NamedTuple/dataclass with named fields.
- No boolean positional parameters (`f(status, job is not None)`): pass the object itself or use a keyword-only/enum argument.
- A sentence built by several conditional `+=` steps: build a list of parts and join it, with a one-line example of the final output above it.
- Hints and messages must be true for every input kind they can see (e.g. a field that only one job type has); branch on the kind instead of covering all in one sentence.
- Copying an existing block for the third time: extract a helper, or at least call out the duplication (and leave it if refactoring the old copies is out of scope).
- Comments explain why, not what; names say what a value is (`console_path`, not `fragment`).

### 1. Test the happy path, not only the failure path
- For every gate/check/validator, test three inputs: should pass, should block, malformed input.
- Example: `jq -e` exits 4 on empty output, so `.[]` over an empty array fails. Use `join("\n")` or `// empty` deliberately. Run the real command on sample data for empty, one, many.
- After clearing a pre-existing problem, re-ask: which path is now the normal one, and was it ever exercised?

### 2. Approval must bind to the exact thing executed
- Any "plan, approve, apply" flow: the apply must use the identical object (full 40-char SHA, plan file, or a digest of the reviewed changes). Re-planning after approval is not the approved plan.
- Refs like `main`, tags and short SHAs move; require a full SHA and validate with `^[0-9a-f]{40}$` in the first job.
- Different environments have different secrets and vars; two jobs can silently see different inputs.

### 3. Least privilege, and no weakening fallbacks
- For each IAM action, check whether it supports resource-level scoping (e.g. `DeregisterTaskDefinition`) and split it from the `Resource: "*"` statement.
- Never document a fallback that drops an approval/environment condition for prod. Fail closed; relaxing is dev-only and must say so.
- Any permission or behaviour beyond what the ticket asked for (e.g. a read added for idempotency to a "write-only" role) gets an inline comment saying it's extra and why, next to the grant.
- Narrowed IAM changes need a re-apply of the module to take effect; say so.
- Roles that a service assumes on behalf of a human session (e.g. SageMaker Pipelines started from Doormat/SSO) need `sts:SetSourceIdentity` in the trust, and so does every downstream role the identity propagates to. Services may also tag what they create (needs `AddTags`). A minimal policy that passes review can still fail at runtime: prove it with one real run before calling it done.
- Orchestrators read job outputs with their own role, not the job's: e.g. SageMaker Pipelines PropertyFiles need s3:GetObject on that path for the pipeline role. When a step's output feeds the orchestrator, grant the orchestrator role read on that exact path.
- Keep bootstrap-managed IAM policies outside a CI/TFC role's own writable policy ARN patterns; compare exact names and check whether `CreatePolicyVersion` could rewrite a policy attached to that same role.

### 4. Configured is not the same as effective
- Trace every variable to where it is read: GitHub `vars.*` and `secrets.*` are not exported to the shell; they must be mapped into the step `env:`.
- A success signal must cover every changed component (app and worker, not only app).
- Do not assume the code at runtime is the newest: a job may check out an old SHA, so do not depend on outputs or files only newer code defines. Read from state or the live system instead.
- When one block is duplicated (dev/prod), fix all copies and grep for the pattern.
- Path-filtered CI: for every file an automation (Dependabot, codegen) can change, confirm some `pull_request` workflow's `paths:` matches it; otherwise the PR runs no checks. Don't claim "CI covers it" without checking the filters.
- Dependabot-triggered runs read only Dependabot secrets, not Actions secrets. When a workflow adds a `secrets.*` input, check Dependabot PRs still pass (store it there too, or gate the job).
- A linter passing is not proof it checked the thing you care about: feed it a deliberately broken sample of *that* case (e.g. actionlint skips input checks for SHA-pinned actions).

### 5. Process
- Never print or paste secret values (macOS `sed` lacks `\s`; use `[[:space:]]` or `awk`).
- Read-only on external services unless approved; confirm the account (dev vs prod) before any write.
- Shared env applied from a branch (e.g. an `apply-dev` label) resets it to *your* branch: resources a teammate applied from an unmerged branch get destroyed. Before applying, check the channel and run a plan; any destroy your diff doesn't explain means stop and ask.

## Adding lessons
After each review round, add one short bullet under the matching category (or a new category): the mistake, the general rule, and a concrete check. Keep entries generic, not tied to one PR. Do not store secrets or real identifiers.
