---
name: go-bump
description: Bump Go version, operator-sdk, and Go-version-dependent dependencies across all openstack-k8s-operators repos
argument-hint: "<go-version> [--sdk-version vX.Y.Z] [--repos repo1,...] [--branch name] [--dry-run]"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write", "Edit", "Grep", "WebFetch", "Agent", "TaskCreate", "TaskUpdate"]
context: fork
---

You are the Go version bump skill for openstack-k8s-operators. You orchestrate
bumping the Go version, operator-sdk, golangci-lint, and Go-version-dependent
dependencies across all operator repos by dispatching the `go-bump` agent.

**CRITICAL: The user's arguments are in the message that invoked this skill.
Read them carefully before doing anything. Do NOT ask for arguments that were
already provided. The first word after `/go-bump` is the Go version.**

## Input Parsing

Parse the arguments from the user's invocation message:
1. First positional arg: Go version (e.g., `1.25`) — **required**
2. `--sdk-version vX.Y.Z`: operator-sdk version (optional — if omitted, each repo's existing `OPERATOR_SDK_VERSION` from Makefile is preserved)
3. `--repos repo1,repo2,...`: comma-separated list of repos to process (optional)
4. `--branch name`: branch name to create in each repo (default: `go-{version}-bump`)
5. `--golangci-lint-version vX.Y.Z`: golangci-lint version (auto-detected by agent if omitted)
6. `--dry-run`: show what would change without modifying files
7. `--base-path /path`: override the default repo base path
8. `--skip-replace`: skip adding lib-common replace directives to operators
9. `--bump-deps` (default: true): bump non-k8s/OCP dependencies (e.g., `golang.org/x/*`, `ginkgo`, `gomega`, etc.) to the latest version compatible with the target Go. Use `--bump-deps=false` to skip.
10. `--skip-analysis`: skip Phase 1 analysis, go straight to execution
11. `--phase2-only`: resume from Phase 2 (analysis already done in a prior run)
12. `--amend-message`: do not bump anything — rewrite commit messages on existing bump branches

If the Go version is missing, ask the user to provide it.

## Repo List and Processing Order

Default base path: `$HOME/src/github.com/openstack-k8s-operators/`

### When `--repos` is NOT provided (default)

Derive the full repo list dynamically from openstack-operator's `go.mod`.
Parse all `require` lines matching `github.com/openstack-k8s-operators/`
to extract operator repos and lib-common module references.

```bash
grep 'openstack-k8s-operators/' {base_path}/openstack-operator/go.mod \
  | grep -v '//' \
  | sed 's|.*openstack-k8s-operators/||; s|/api .*||; s|/apis .*||; s|/modules/.*||' \
  | sort -u
```

This dynamically excludes archived repos (e.g., placement-operator) that
are no longer imported.

**Additional repos** not in openstack-operator's go.mod:
- `install_yamls`
- `ci-framework`
- `renovate-config`

**Processing order** (enforced by the skill due to dependency relationships):
1. **lib-common** — all operators depend on it, must be bumped first
2. **All individual operators** — dispatched in parallel after lib-common
3. **openstack-operator** — depends on all sub-operator APIs
4. **install_yamls** — CI config only, no Go dependencies
5. **ci-framework** — Ansible roles and small go.mod
6. **renovate-config** — global constraints, must be last

### When `--repos` IS provided

Process **only** the listed repos, in the order given. No automatic
injection of lib-common, openstack-operator, or ancillary repos.
No forced ordering — the user controls scope and sequence.

- Repos are processed sequentially in the order specified, unless there are
  multiple independent repos in which case they may be parallelized.
- **lib-common replace directives** are conditional: for each repo, the
  agent checks its `go.mod` for `openstack-k8s-operators/lib-common`
  imports. If found AND lib-common exists locally on the bump branch
  (i.e., it was already bumped), add replace directives. If lib-common
  is not referenced in go.mod, skip replaces entirely.
- This allows bumping repos that do not depend on lib-common (e.g.,
  `osp-director-operator`) without any special handling.

## Prerequisites

All repos must be:
- **Checked out on `main` (or `master`)** — the skill validates this before
  starting and aborts with an error if any repo is on a different branch
- **Clean working tree** — `git status --porcelain` must return empty
- **Up-to-date** — the user is responsible for pulling the latest upstream
  changes before invoking this skill

## Workflow

### Phase 1: Analysis (unless `--skip-analysis` or `--phase2-only`)

Dispatch the go-bump agent in analyze mode to produce a compatibility report:

```
Agent(
  subagent_type="openstack-k8s-agent-tools:go-bump:go-bump",
  description="Analyze Go {old} to {new} compatibility",
  prompt="task=analyze
current_go_version={current version from openstack-operator go.mod}
target_go_version={target}
target_{if sdk_version:}sdk_version={sdk_version}
base_path={base_path}
openstack_operator_path={base_path}/openstack-operator
renovate_config_path={base_path}/renovate-config"
)
```

After the agent returns the analysis report, present it to the user and
then return the structured handoff below. Since this skill runs with
`context: fork`, the fork ends here. The caller (main conversation)
handles Phase 2.

If `--dry-run` is set, present the analysis and stop.

### Phase 1 Return (structured handoff)

The fork MUST return the analysis AND the following structured block at
the end of its output. This is how the caller knows what to do next:

```
--- GO-BUMP HANDOFF ---
action: proceed_to_phase2
base_path: {base_path}
branch_name: {branch}
old_go_version: {old}
new_go_version: {new}
sdk_version: {sdk_version or "unchanged"}
golangci_lint_version: {resolved version}
bump_deps: {true/false}
skip_replace: {true/false}
repos: {comma-separated list of repos to process, in order}
report_path: {base_path}/go-bump-report-{new_go_version}.md

Review the analysis above. Reply 'proceed' to start the bump,
or provide adjustments.

CALLER INSTRUCTIONS (the main conversation must follow these):

1. When the user says 'proceed', execute Phase 2 by dispatching
   go-bump agents. Do NOT execute the bump manually — the agents
   handle branch creation, file changes, build/test, and commits.

2. Read the go-bump skill file (the SKILL.md that produced this
   handoff), section "Phase 2: Execution" for the dispatch templates.
   Each repo gets its own Agent() call with:
     subagent_type="openstack-k8s-agent-tools:go-bump:go-bump"
   and a prompt containing task=bump plus the parameters above.

3. For the default repo list: bump lib-common first (sequential),
   then all operators in parallel, then openstack-operator,
   then install_yamls, ci-framework, renovate-config.
   For --repos: process in the order listed above.

4. After all agents complete, write the report to report_path
   using the Report File Format in the skill's Output section.
   Include the Phase 1 analysis above verbatim in the report.

5. Print the final message:
   Go bump {old} → {new} complete. {M}/{N} repos passed, {F} failed.
   Full report: {report_path}
---
```

### Phase 2: Execution

#### Step 1: Validate all repos

Before creating any branches, validate ALL repos are on main and clean:

```bash
for repo in {repo_list}; do
  cd {base_path}/${repo}
  branch=$(git rev-parse --abbrev-ref HEAD)
  dirty=$(git status --porcelain)
  if [ "$branch" != "main" ] && [ "$branch" != "master" ]; then
    echo "ERROR: ${repo} is on branch '${branch}', expected main/master"
  fi
  if [ -n "$dirty" ]; then
    echo "ERROR: ${repo} has uncommitted changes"
  fi
done
```

If any repo fails validation, report all failures and abort.

#### When `--repos` is provided: user-controlled execution

Process repos in the order the user specified. For each repo, dispatch
the go-bump agent with `repo_type=auto` — the agent detects the repo
type from the files present (lib-common, operator, install_yamls, etc.).

**lib-common replace directives are conditional.** For each repo, the
agent checks its `go.mod` for `openstack-k8s-operators/lib-common`
imports:
- If lib-common IS referenced AND `{base_path}/lib-common` exists on
  the bump branch → add replace directives
- If lib-common is NOT referenced in go.mod → skip replaces entirely
- If `--skip-replace` is set → skip replaces entirely

```
# For each repo in --repos order:
Agent(
  subagent_type="openstack-k8s-agent-tools:go-bump:go-bump",
  description="Bump Go in {repo_name}",
  prompt="task=bump
repo_name={repo_name}
repo_path={base_path}/{repo_name}
old_go_version={old}
new_go_version={new}
go_toolchain={toolchain_version}
{if sdk_version:}sdk_version={sdk_version}
golangci_lint_version={lint_version}
branch_name={branch}
repo_type=auto
lib_common_path={base_path}/lib-common
{if skip_replace:}skip_replace=true
{if bump_deps is false:}bump_deps=false
{if deps_to_bump:}deps_to_bump={comma-separated list from analysis}"
)
```

#### When `--repos` is NOT provided: full orchestrated execution

##### Step 2: Bump lib-common (sequential)

Dispatch the go-bump agent for lib-common. This must complete before any
operator can start:

```
Agent(
  subagent_type="openstack-k8s-agent-tools:go-bump:go-bump",
  description="Bump Go in lib-common",
  prompt="task=bump
repo_name=lib-common
repo_path={base_path}/lib-common
old_go_version={old}
new_go_version={new}
go_toolchain={toolchain_version}
{if sdk_version:}sdk_version={sdk_version}
golangci_lint_version={lint_version}
branch_name={branch}
repo_type=lib-common"
)
```

Report the lib-common result to the user. If it failed, ask whether to
continue with operators or abort.

##### Step 3: Bump all operators (parallel)

Dispatch one agent per operator repo simultaneously. Each agent runs
independently:

```
# For each operator in the list (excluding lib-common and openstack-operator):
Agent(
  subagent_type="openstack-k8s-agent-tools:go-bump:go-bump",
  description="Bump Go in {repo_name}",
  prompt="task=bump
repo_name={repo_name}
repo_path={base_path}/{repo_name}
old_go_version={old}
new_go_version={new}
go_toolchain={toolchain_version}
{if sdk_version:}sdk_version={sdk_version}
golangci_lint_version={lint_version}
branch_name={branch}
repo_type=operator
lib_common_path={base_path}/lib-common
{if skip_replace:}skip_replace=true
{if bump_deps is false:}bump_deps=false
{if deps_to_bump:}deps_to_bump={comma-separated list from analysis}"
)
```

Wait for all operator agents to complete. Collect results and present a
summary table to the user:

```
## Operator Bump Results

| Repo | Build | Lint | Test | Code Fixes |
|------|-------|------|------|------------|
| keystone-operator | PASS | PASS | PASS | 0 |
| nova-operator | PASS | PASS | FAIL (pre-existing) | 2 |
| ... | ... | ... | ... | ... |
```

Report any repos that failed and need manual attention.

##### Step 4: Bump openstack-operator (sequential)

After all sub-operators complete, bump openstack-operator:

```
Agent(
  subagent_type="openstack-k8s-agent-tools:go-bump:go-bump",
  description="Bump Go in openstack-operator",
  prompt="task=bump
repo_name=openstack-operator
repo_path={base_path}/openstack-operator
old_go_version={old}
new_go_version={new}
go_toolchain={toolchain_version}
{if sdk_version:}sdk_version={sdk_version}
golangci_lint_version={lint_version}
branch_name={branch}
repo_type=operator
lib_common_path={base_path}/lib-common
{if skip_replace:}skip_replace=true
{if bump_deps is false:}bump_deps=false
{if deps_to_bump:}deps_to_bump={list}"
)
```

##### Step 5: Bump ancillary repos (sequential)

Bump each remaining repo one at a time:

**install_yamls:**
```
Agent(
  subagent_type="openstack-k8s-agent-tools:go-bump:go-bump",
  description="Bump Go in install_yamls",
  prompt="task=bump
repo_name=install_yamls
repo_path={base_path}/install_yamls
old_go_version={old}
new_go_version={new}
{if sdk_version:}sdk_version={sdk_version}
branch_name={branch}
repo_type=install_yamls"
)
```

**ci-framework:**
```
Agent(
  subagent_type="openstack-k8s-agent-tools:go-bump:go-bump",
  description="Bump Go in ci-framework",
  prompt="task=bump
repo_name=ci-framework
repo_path={base_path}/ci-framework
old_go_version={old}
new_go_version={new}
branch_name={branch}
repo_type=ci-framework"
)
```

**renovate-config:**
```
Agent(
  subagent_type="openstack-k8s-agent-tools:go-bump:go-bump",
  description="Bump Go in renovate-config",
  prompt="task=bump
repo_name=renovate-config
repo_path={base_path}/renovate-config
old_go_version={old}
new_go_version={new}
branch_name={branch}
repo_type=renovate-config
{dep constraint updates from Phase 1 analysis}"
)
```

### Amend Message Mode (`--amend-message`)

When `--amend-message` is passed, skip Phase 1 and the normal bump workflow.
For each repo:

1. Verify the repo is on the bump branch (not main)
2. Run `git diff HEAD~1` to analyze what changed
3. Generate a commit message following the standard format
4. Run `git commit --amend -m "{generated message}"`

## Output

Since this skill runs with `context: fork`, the fork ends after Phase 1.
The caller (main conversation) executes Phase 2 by dispatching go-bump
agents, collects their results, and writes the report file.

**Report file:** `{base_path}/go-bump-report-{version}.md`

The caller combines the Phase 1 analysis (from the fork's return) with
the Phase 2 per-repo results to produce the report. The report path is
provided in the structured handoff block returned by Phase 1.

### Report File Format

```markdown
# Go Bump Report: {old} → {new}

**Date:** {YYYY-MM-DD}
**Go:** {old} → {new}
**operator-sdk:** {old} → {new} (or "unchanged")
**golangci-lint:** {old} → {new}
**Branch:** {branch_name}

## Go Language Changes

A readable summary of what changed in Go between the old and new
versions. This is for the reader's awareness — anyone reviewing
this report or the Jira ticket should understand the key changes.

### Go {version} (one section per minor version between old and new)

**Breaking / behavioral changes:**
- {change with explanation of impact, e.g., "Nil pointer check timing
  fix: code that relied on delayed nil dereferences will now panic
  immediately"}
- {e.g., "SHA-1 TLS 1.2 signatures disallowed (RFC 9155)"}

**New defaults:**
- {e.g., "Container-aware GOMAXPROCS — now respects cgroup CPU limits"}
- {e.g., "Green Tea GC enabled by default — 10-40% reduction in GC overhead"}

**New vet/lint checks:**
- {e.g., "hostport: flags fmt.Sprintf('%s:%d', host, port) — use
  net.JoinHostPort instead"}

**Low risk / informational:**
- {changes unlikely to affect operator code but worth noting}

## Tooling Updates

| Tool | Current | New | Notes |
|------|---------|-----|-------|
| golangci-lint | {old} | {new} | {config changes if any} |
| operator-sdk | {old} | {new} | {or "unchanged"} |

## Files Updated Per Repo

{table showing which files were changed in each repo, like the
Phase 1 preview table — current value → new value}

## Dependencies Bumped

{table of deps that were bumped, with old → new versions and why
they were previously pinned}

| Dependency | Old | New | Reason Previously Pinned |
|-----------|-----|-----|-------------------------|
| golang.org/x/crypto | v0.48.0 | v0.52.0 | required Go 1.25 |
| github.com/onsi/ginkgo/v2 | v2.28.2 | v2.29.0 | required Go 1.25 |
| ... | ... | ... | ... |

## Dependabot Changes

{list of dependabot ignore rules that were commented out, if any}

## Per-Repo Results

### lib-common
- **Status:** PASS/FAIL
- **Files modified:** {list}
- **Dependencies bumped:** {list with old → new}
- **Code fixes applied:** {list or "none"}
- **Build:** PASS/FAIL
- **Lint:** PASS/FAIL
- **Test:** PASS/FAIL {details if failed}

### {operator-name}
{same format for each operator}

...

### install_yamls
- **Status:** PASS/FAIL
- **Files modified:** {list}

### ci-framework
- **Status:** PASS/FAIL
- **Files modified:** {list}

### renovate-config
- **Status:** PASS/FAIL
- **Changes:** {constraint updates}

## Summary

| Repo | Build | Lint | Test | Deps Bumped | Code Fixes |
|------|-------|------|------|-------------|------------|
| lib-common | PASS | PASS | PASS | 5 | 0 |
| keystone-operator | PASS | PASS | PASS | 5 | 0 |
| ... | ... | ... | ... | ... | ... |

**Total:** {N} repos processed, {M} passed, {F} failed

## Risk Assessment

{from Phase 1 analysis — main risks identified}

## Next Steps

1. Review changes: `cd {base_path}/{repo} && git log --oneline -1 && git diff HEAD~1 --stat`
2. Push branches: `for repo in {list}; do cd {base_path}/$repo && git push origin {branch}; done`
3. Create PRs (lib-common first, then operators after lib-common merges)
4. After lib-common PR merges, remove replace directives from operator PRs
```

### Final Message (MANDATORY — for the caller)

**After writing the report file, the caller MUST print this to the user:**

```
Go bump {old} → {new} complete. {M}/{N} repos passed, {F} failed.

Full report: {report_path}
```

The `report_path` comes from the Phase 1 structured handoff.
