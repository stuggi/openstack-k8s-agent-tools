---
name: ocp-bump
description: Bump openshift/api, k8s.io, controller-runtime, and external dependencies to a target OCP release across all openstack-k8s-operators repos
argument-hint: "<ocp-version> [--repos repo1,...] [--branch name] [--cert-manager-version X.Y.Z] [--dry-run]"
user-invocable: true
allowed-tools: ["Bash", "Read", "Write", "Edit", "Grep", "WebFetch", "Agent", "TaskCreate", "TaskUpdate"]
context: fork
---

You are the OCP dependency bump skill for openstack-k8s-operators. You
orchestrate bumping openshift/api, k8s.io/*, controller-runtime, and external
dependencies to a target OCP release across all operator repos by dispatching
the `ocp-bump` agent.

**CRITICAL: The user's arguments are in the message that invoked this skill.
Read them carefully before doing anything. Do NOT ask for arguments that were
already provided. The first word after `/ocp-bump` is the OCP version.**

## Input Parsing

Parse the arguments from the user's invocation message:
1. First positional arg: OCP version (e.g., `4.20`) — **required**
2. `--repos repo1,repo2,...`: comma-separated list of repos to process (optional)
3. `--branch name`: branch name (default: `ocp-{version}-bump`)
4. `--renovate-only`: only update the renovate-config repo
5. `--allow-go-bump`: allow `go mod tidy` to update the `go` directive
6. `--amend-message`: rewrite commit messages on existing bump branches
7. `--dry-run`: show what would change without modifying files
8. `--base-path /path`: override the default repo base path
9. `--skip-replace`: skip adding lib-common replace directives
10. `--analysis-file /path`: skip Phase 1, use a previously written analysis file (e.g. from a `--dry-run`). The skill reads the file, extracts resolved versions, and goes straight to the Phase 1 handoff (or Phase 2 execution).
11. `--crd-schema-version X.Y`: set `CRD_SCHEMA_CHECKER_VERSION` to `release-{X.Y}` in Makefiles. Should be the lowest supported OCP version (optional — if omitted, not changed).

**Version override parameters** (optional — all versions are resolved
automatically from upstream OCP release branches if not provided):
10. `--cert-manager-version X.Y.Z`: cert-manager version (cannot be auto-resolved without OCP cluster access)
11. `--cmctl-version X.Y.Z`: cmctl version
12. `--metal3-version X.Y.Z`: metal3 baremetal-operator/apis version
13. `--operator-framework-api-version X.Y.Z`: operator-framework/api version
14. `--network-attachment-definition-version X.Y.Z`: network-attachment-definition-client version
15. `--frr-k8s-version X.Y.Z`: metallb/frr-k8s version

When provided, the version is used for the go.mod bump. The Renovate
bound is derived automatically: the next minor version is excluded
(e.g., `--cert-manager-version 1.19.6` → renovate bound `< 1.20.0`).

If the OCP version is missing, ask the user to provide it.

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

**Additional repo** not in openstack-operator's go.mod:
- `renovate-config`

**Processing order** (enforced by the skill due to dependency relationships):
1. **lib-common** — all operators depend on it, must be bumped first
2. **All individual operators** — dispatched in parallel after lib-common
3. **openstack-operator** — depends on all sub-operator APIs
4. **renovate-config** — global constraints, must be last

### When `--repos` IS provided

Process **only** the listed repos, in the order given. No automatic
injection of lib-common, openstack-operator, or renovate-config.

- lib-common replace directives are conditional: the agent checks each
  repo's go.mod for lib-common imports. If found AND lib-common exists
  locally on the bump branch, add replace directives. If not referenced,
  skip replaces.

## Version Resolution

Versions are always resolved from upstream OCP release branches. No
local version mapping file is needed. User-provided `--*-version`
overrides take precedence over resolved values.

### Auto-Resolution Sources

| Dependency | Source repo | Branch | How |
|---|---|---|---|
| k8s.io/* | `openshift/api` | `release-{version}` | grep `k8s.io/api` in go.mod |
| controller-runtime | derived | — | k8s_minor - 12 |
| openshift/api commit | `openshift/api` | `release-{version}` | `git ls-remote` |
| cert-manager | target OCP cluster | — | `oc get csv` (or `--cert-manager-version`) |
| metal3 | `openshift/baremetal-operator` | `release-{version}` | grep in go.mod |
| operator-framework/api | `openshift/operator-framework-olm` | `release-{version}` | grep in go.mod |
| network-attachment-definition | `openshift/multus-cni` | `release-{version}` | grep in go.mod |
| frr-k8s | `openshift/metallb` | `release-{version}` | grep in go.mod |

Resolution commands:
```bash
# k8s.io version
curl -s "https://raw.githubusercontent.com/openshift/api/release-{version}/go.mod" \
  | grep "k8s.io/api "

# openshift/api latest commit
git ls-remote https://github.com/openshift/api.git refs/heads/release-{version} | cut -f1

# metal3
curl -s "https://raw.githubusercontent.com/openshift/baremetal-operator/release-{version}/go.mod" \
  | grep "metal3-io/baremetal-operator/apis"

# operator-framework/api
curl -s "https://raw.githubusercontent.com/openshift/operator-framework-olm/release-{version}/go.mod" \
  | grep "operator-framework/api " | head -1

# network-attachment-definition
curl -s "https://raw.githubusercontent.com/openshift/multus-cni/release-{version}/go.mod" \
  | grep "network-attachment-definition-client"

# frr-k8s
curl -s "https://raw.githubusercontent.com/openshift/metallb/release-{version}/go.mod" \
  | grep "metallb/frr-k8s"

# cert-manager (from target OCP cluster — requires oc login)
oc get csv -n cert-manager-operator \
  -l operators.coreos.com/cert-manager-operator.cert-manager-operator \
  -o jsonpath='{.items[0].metadata.name}' | sed 's/cert-manager-operator.v//'
```

Resolved values are passed directly to the agents — no file is written.

## Prerequisites

All repos must be:
- **Checked out on `main` (or `master`)** — the skill validates this before
  starting and aborts with an error if any repo is on a different branch
- **Clean working tree** — `git status --porcelain` must return empty
- **Up-to-date** — the user is responsible for pulling latest upstream

## Workflow

### Phase 1: Analysis (unless `--analysis-file` or `--amend-message`)

If `--analysis-file` is provided, skip the agent dispatch. Read the file,
extract the resolved versions (k8s, controller-runtime, openshift/api commit,
cert-manager, cmctl) from the analysis tables, and proceed directly to the
Phase 1 handoff with those values.

Otherwise, dispatch the ocp-bump agent in analyze mode:

```
Agent(
  subagent_type="openstack-k8s-agent-tools:ocp-bump:ocp-bump",
  description="Analyze OCP {version} compatibility",
  prompt="task=analyze
ocp_version={version}
openstack_operator_path={base_path}/openstack-operator
base_path={base_path}
{for each --*-version override provided:}{dep}_version={value}"
)
```

After the agent returns the analysis, write it to a file for review:

```
{base_path}/ocp-bump-analysis-{ocp_version}.md
```

Present the file path to the user and return the structured handoff below.
Since this skill runs with `context: fork`, the fork ends here.

If `--dry-run` is set, write the analysis file and stop.

### Phase 1 Return (structured handoff)

The fork MUST return the analysis AND the following structured block:

```
--- OCP-BUMP HANDOFF ---
action: proceed_to_phase2
ocp_version: {version}
base_path: {base_path}
branch_name: {branch}
k8s_version: v0.{minor}.{patch}
cr_version: v0.{minor}.{patch}
openshift_api_commit: {sha}
cert_manager_version: v{version}
cmctl_version: v{version}
allow_go_bump: {true/false}
skip_replace: {true/false}
repos: {comma-separated list of repos to process, in order}
analysis_path: {base_path}/ocp-bump-analysis-{ocp_version}.md
report_path: {base_path}/ocp-bump-report-{ocp_version}.md

Review the analysis at {analysis_path}. Reply 'proceed' to start the bump,
or provide adjustments.

CALLER INSTRUCTIONS (the main conversation must follow these):

1. When the user says 'proceed', execute Phase 2 by dispatching
   ocp-bump agents. Do NOT execute the bump manually — the agents
   handle branch creation, file changes, build/test, and commits.

2. Read the ocp-bump skill file (the SKILL.md that produced this
   handoff), section "Phase 2: Execution" for the dispatch templates.
   Each repo gets its own Agent() call with:
     subagent_type="openstack-k8s-agent-tools:ocp-bump:ocp-bump"
   and a prompt containing task=bump plus the parameters above.

3. For the default repo list: bump lib-common first (sequential),
   then all operators in parallel, then openstack-operator,
   then renovate-config.
   For --repos: process in the order listed above.

4. After all agents complete, write the report to report_path.

5. Print the final message:
   OCP {version} bump complete. {M}/{N} repos passed, {F} failed.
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

Process repos in the order specified. For each repo:

```
Agent(
  subagent_type="openstack-k8s-agent-tools:ocp-bump:ocp-bump",
  description="OCP {version} bump in {repo_name}",
  prompt="task=bump
repo_name={repo_name}
repo_path={base_path}/{repo_name}
ocp_version={version}
branch_name={branch}
repo_type=auto
k8s_version={k8s_version}
cr_version={cr_version}
openshift_api_commit={commit}
cert_manager_version={cert_manager_version}
cmctl_version={cmctl_version}
lib_common_path={base_path}/lib-common
{if skip_replace:}skip_replace=true
{if allow_go_bump:}allow_go_bump=true
{if crd_schema_version:}crd_schema_version={crd_schema_version}"
)
```

#### When `--repos` is NOT provided: full orchestrated execution

##### Step 2: Bump lib-common (sequential)

```
Agent(
  subagent_type="openstack-k8s-agent-tools:ocp-bump:ocp-bump",
  description="OCP {version} bump in lib-common",
  prompt="task=bump
repo_name=lib-common
repo_path={base_path}/lib-common
ocp_version={version}
branch_name={branch}
repo_type=lib-common
k8s_version={k8s_version}
cr_version={cr_version}
openshift_api_commit={commit}
cert_manager_version={cert_manager_version}
cmctl_version={cmctl_version}
{if allow_go_bump:}allow_go_bump=true"
)
```

Report the result. If failed, ask whether to continue or abort.

##### Step 3: Bump all operators (parallel)

Dispatch one agent per operator simultaneously:

```
# For each operator (excluding lib-common and openstack-operator):
Agent(
  subagent_type="openstack-k8s-agent-tools:ocp-bump:ocp-bump",
  description="OCP {version} bump in {repo_name}",
  prompt="task=bump
repo_name={repo_name}
repo_path={base_path}/{repo_name}
ocp_version={version}
branch_name={branch}
repo_type=operator
k8s_version={k8s_version}
cr_version={cr_version}
openshift_api_commit={commit}
cert_manager_version={cert_manager_version}
cmctl_version={cmctl_version}
lib_common_path={base_path}/lib-common
{if skip_replace:}skip_replace=true
{if allow_go_bump:}allow_go_bump=true
{if crd_schema_version:}crd_schema_version={crd_schema_version}"
)
```

Wait for all agents. Present summary table:

```
## Operator Bump Results

| Repo | Build | Lint | Test | Code Fixes |
|------|-------|------|------|------------|
| keystone-operator | PASS | PASS | PASS | 0 |
| ... | ... | ... | ... | ... |
```

##### Step 4: Bump openstack-operator (sequential)

After all sub-operators complete:

```
Agent(
  subagent_type="openstack-k8s-agent-tools:ocp-bump:ocp-bump",
  description="OCP {version} bump in openstack-operator",
  prompt="task=bump
repo_name=openstack-operator
repo_path={base_path}/openstack-operator
ocp_version={version}
branch_name={branch}
repo_type=operator
k8s_version={k8s_version}
cr_version={cr_version}
openshift_api_commit={commit}
cert_manager_version={cert_manager_version}
cmctl_version={cmctl_version}
lib_common_path={base_path}/lib-common
{if skip_replace:}skip_replace=true
{if allow_go_bump:}allow_go_bump=true
{if crd_schema_version:}crd_schema_version={crd_schema_version}"
)
```

##### Step 5: Bump renovate-config (sequential)

```
Agent(
  subagent_type="openstack-k8s-agent-tools:ocp-bump:ocp-bump",
  description="OCP {version} bump in renovate-config",
  prompt="task=bump
repo_name=renovate-config
repo_path={base_path}/renovate-config
ocp_version={version}
branch_name={branch}
repo_type=renovate-config
k8s_version={k8s_version}
cr_version={cr_version}
cert_manager_version={cert_manager_version}
cmctl_version={cmctl_version}
{renovate bound updates from Phase 1}"
)
```

### Amend Message Mode (`--amend-message`)

Skip Phase 1 and the normal bump workflow. For each repo:

1. Verify the repo is on the bump branch
2. Run `git diff HEAD~1` to analyze what changed
3. Generate a commit message following the standard format
4. Run `git commit --amend -m "{generated message}"`

## Output

Since this skill runs with `context: fork`, the fork ends after Phase 1.
The caller executes Phase 2 by dispatching ocp-bump agents, collects
results, and writes the report file.

**Report file:** `{base_path}/ocp-bump-report-{ocp_version}.md`

### Report File Format

```markdown
# OCP Bump Report: OCP {old} → {new}

**Date:** {YYYY-MM-DD}
**OCP:** {old} → {new}
**k8s.io:** v{old} → v{new}
**controller-runtime:** v{old} → v{new}
**openshift/api:** release-{old} → release-{new}
**Branch:** {branch_name}

## Version Changes

| Dependency | Old | New |
|---|---|---|
| k8s.io/* | v{old} | v{new} |
| controller-runtime | v{old} | v{new} |
| openshift/api | {old_commit} | {new_commit} |
| cert-manager | v{old} | v{new} |
| cmctl | v{old} | v{new} |
| ENVTEST_K8S_VERSION | {old} | {new} |

## Breaking Changes

{from Phase 1 analysis}

## Per-Repo Results

### lib-common
- **Status:** PASS/FAIL
- **Files modified:** {list}
- **Code fixes applied:** {list or "none"}
- **Build:** PASS/FAIL
- **Lint:** PASS/FAIL
- **Test:** PASS/FAIL

### {operator-name}
{same format}

### renovate-config
- **Status:** PASS/FAIL
- **Changes:** {constraint updates}

## Summary

| Repo | Build | Lint | Test | Code Fixes |
|------|-------|------|------|------------|
| lib-common | PASS | PASS | PASS | 0 |
| ... | ... | ... | ... | ... |

**Total:** {N} repos processed, {M} passed, {F} failed

## Next Steps

1. Review: `cd {base_path}/{repo} && git log --oneline -1 && git diff HEAD~1 --stat`
2. Push: `for repo in {list}; do cd {base_path}/$repo && git push origin {branch}; done`
3. Create PRs (lib-common first, then operators after lib-common merges)
4. After lib-common merges, remove replace directives from operator PRs
```

### Final Message (MANDATORY)

After writing the report, the caller MUST print:

```
OCP {version} bump complete. {M}/{N} repos passed, {F} failed.
Full report: {report_path}
```
