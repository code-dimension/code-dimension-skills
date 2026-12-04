---
name: openspec-reconcile-specs
description: Reconcile main OpenSpec specs with manually implemented behavior using local changes, a description, or selected Git commits. Use for spec drift after code-first development; syncing existing change delta specs is a separate workflow.
metadata:
  author: code-dimension
  version: 1.0
---

# Reconcile specs with implemented behavior

Identify behavioral drift and update the affected main specs when synchronization
is requested. Code is evidence of behavior, not proof that every change is
intended. Document supported product rules, not implementation details or bugs.
Only edit main spec files in the resolved OpenSpec root. Do not modify application
code, active changes, or archives; do not stage, commit, or normalize the worktree.

## Select the evidence

Respect user-supplied paths, descriptions, baselines, commit ranges, and requested
commit counts. Announce the source and exact comparison scope before analysis.

- **No scope supplied:** map staged, unstaged, deleted, and untracked paths with
  `git status --short`. Use all local changes if any exist. If the worktree is
  clean, ask for paths, a description, or a commit scope; do not select recent
  commits arbitrarily.
- **Local changes:** inspect staged and unstaged changes and enumerate untracked,
  non-ignored files, including files inside new directories. Read relevant new
  text files explicitly; ordinary diffs omit them. Include renames and deletions.
  Use final worktree content to resolve overlapping staged and unstaged edits.
  On an unborn branch, inspect the index and untracked files without assuming
  HEAD exists.
- **Description:** use the user's account to locate affected capabilities and
  connected implementation. Separate declared intent from verified behavior.
  If implementation is unavailable or contradicts the account, report that gap;
  do not present the description as verified implementation or silently document
  unimplemented behavior.
- **Baseline or commits:** establish explicit base and end revisions before
  reading patches. A baseline means that revision to HEAD unless another end
  is supplied. A selected commit is compared with its parent; for a requested
  sequence, compare the parent of the first selected commit to the selected end.
  Use an empty-tree comparison for a root commit. Respect explicit range semantics,
  including merge-base semantics for three-dot comparisons. Explain merge
  parent choices and ask if they materially change an ambiguous scope.

Never silently replace an unavailable revision or truncated evidence with another
scope. State omitted files and coverage limits; a bounded analysis does not prove
the whole repository is synchronized. Skip generated output and dependencies;
inspect scripts, configuration, and lockfile changes when they affect behavior.
Do not print credentials or secrets while inspecting files.

## Investigate Git progressively

Follow the environment's command-prefix conventions for all examples below.
Start with a path inventory and diff summary, then inspect focused patches and
the connected implementation. Avoid dumping repository-wide patches.

```text
git status --short
git diff --name-status HEAD -- <paths>
git diff --stat HEAD -- <paths>
git diff -U1 -- <paths>
git diff --cached -U1 -- <paths>
git ls-files --others --exclude-standard
git diff <base> <end> -- <paths>
git show <end>:<path>
```

Keep paths quoted as needed and separate revisions from paths with `--`. If
automating Git reads, use argument arrays and NUL-delimited path output rather
than shell interpolation or parsing human-oriented rename/status strings.

Distinguish current state, focused differences, and provenance. Do not consult
history to answer an invariant that can be checked in the selected code snapshot.
For commit analysis, inspect the final tree, callers, and tests at the selected
end revision without checking it out. Do not attribute unrelated local edits to
those commits. Assess cumulative behavior so reverted intermediate changes do
not become new requirements.

When a historical question remains, state it and bound the investigation by path,
symbol, and revisions where known:

```text
git log --oneline <base>..<end> -- <path>
git log -S'<symbol>' -- <path>
git blame -L <start>,<end> <revision> -- <path>
git show <commit> -- <path>
```

Inspect parent relationships, merges, or earlier names only when necessary to
establish the comparison or trace the behavior. Stop when the question is answered.
Do not scan all branches or commits speculatively. Progressive reading must still
cover the selected scope; it is not permission to silently discard changes.
Commit messages and blame support provenance, not correctness or authorization.

## Locate the specification baseline

Read applicable AGENTS.md instructions and OpenSpec configuration. Resolve the
planning root independently from the Git root; do not assume the current directory
contains the specs. Check installed CLI help before relying on version-dependent
commands. Where supported, use `openspec context --json` and its `root.path`;
on older CLIs, locate the nearest ancestor containing `openspec/` and verify it.
If the user selects a registered store, resolve its ID with
`openspec store list --json` and carry `--store <id>` through supported commands.
Never replace an unresolved selected store with a local root. If no root can be
established, report the problem and stop before writing; do not initialize one.

Inventory current main specs and active changes, using `openspec list --specs --json`
and `openspec list --json` where supported. Read capability purposes and
requirement headings to identify candidates, then read the relevant scenarios.
Use search as navigation, not a keyword score or proof of a match. Follow domain
relationships and widen the search if the initial candidates do not explain a
change; consider a new capability only after checking existing coverage.

If an existing change's delta specs already describe the implementation, identify
the change and route that portion through the delta-to-main synchronization
workflow. Use an available skill for that workflow, or report the handoff if none
is installed; do not independently rewrite the same main requirements. Resolve
conflicting active planning before editing affected requirements, while continuing
independent findings. Do not rewrite archives.

For historical analysis, compare the selected behavior with current main specs
before proposing edits. They may already document or supersede those commits.
Check the current implementation or focused provenance if needed to establish
whether a historical rule is still current; keep that evidence separate from the
selected snapshot. Never regress newer specs to an older implementation. Leave
disputed requirements unchanged and ask which behavior is intended.

## Determine behavioral drift

Follow relevant changes into callers, routes, validation, persistence, config,
and tests as needed to establish observable behavior. A new file alone does not
prove a feature is integrated. A removed test or file alone does not prove a
requirement was retired. Distinguish static evidence from exercised behavior.

Map each finding to a capability, requirement, and scenario:

| Finding | Action |
| --- | --- |
| Already documented, reverted, or internal refactoring | No spec edit |
| Integrated behavior missing from specs | Propose the smallest supported addition |
| Existing requirement changed or removed | Establish whether the contradiction is intentional |
| Likely regression or violation of project rules | Report a code issue; preserve the requirement |
| Ambiguous, unwired, or insufficient evidence | State what is missing; leave unresolved |

Present each proposed edit with code paths/lines or commit references, the current
spec location, observed before/after behavior, and the requirement/scenario change.
Separate uncertainty from supported findings. Do not translate every changed
function, schema field, or internal refactor into a product requirement.

## Synchronize supported findings

A request to analyze or propose is read-only. A request to synchronize or fix drift
authorizes supported spec edits: show what will change and proceed. Ask only for
unresolved intent affecting a concrete finding, not blanket approval of already
authorized updates. Never turn a suspected bug into a requirement automatically.

Before writing, recheck the selected evidence and affected main specs. Reanalyze
intervening changes instead of overwriting them. Apply the resolved project's
spec format and configuration.

- Edit only affected main spec files. Create a capability spec only for a genuinely
  new capability, with a meaningful Purpose; never create a "spec-drift" capability
  as a reconciliation log.
- Preserve main-spec structure: title, Purpose, a single `## Requirements` section,
  and requirements with `#### Scenario:` headings and WHEN/THEN steps. Do not insert
  delta-operation headings into main specs.
- Preserve unrelated requirements, scenarios, names, order, and user edits. Change
  or remove only what the evidence and resolved intent support. Require explicit
  retirement intent before deleting an entire capability spec.
- Do not create a change or revise active planning implicitly. If the user requests
  change-based traceability, use that workflow and sync its deltas rather than
  also editing main specs independently.

Validate main specs with `openspec validate --specs`, retaining the selected store
where applicable, and inspect only the affected spec diff for unintended edits.
If the CLI is unavailable, report validation as not run; do not install it
implicitly. Fix validation issues introduced by this reconciliation and report
preexisting failures without discarding user work. Structural validation does
not establish implementation correctness. Run only targeted, safe implementation
checks needed to resolve disputed behavior; do not mutate live services.

Finish with the exact evidence scope, specs changed or reasons for no change,
unresolved decisions, and checks performed. Mark uncommitted or statically inferred
behavior and any omitted evidence. Omit full diffs and log transcripts unless
requested. Repeating the run over unchanged evidence and specs should make no edits.
