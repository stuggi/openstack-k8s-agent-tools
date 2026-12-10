---
name: ocp-bump
description: Bump openshift/api, k8s.io, controller-runtime, and external dependencies to a target OCP release across all openstack-k8s-operators repos
argument-hint: "<ocp-version> [--repos repo1,...] [--branch name] [--pr] [--depends-on URL] [--cert-manager-version X.Y.Z] [--dry-run]"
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
12. `--pr`: create branches, commits **and PRs** as the run progresses, with full cross-repo wiring (`lib_common_ref` pin + `Depends-On:` footers) and `do-not-merge/hold` on every PR. Without it the skill still runs all stages and writes the lib-common pin, but omits the `Depends-On:` footers and reports the lines to add once the PRs exist.
13. `--depends-on URL`: extra `Depends-On:` footer to add to every service operator commit (repeatable). Applied in addition to the automatic openstack-operator dependency.
14. `--no-service-operators`: run Stage 1 (lib-common) and Stage 2 (openstack-operator) only.
15. `--no-hold`: do **not** apply the `do-not-merge/hold` label. Hold is the default and should only be disabled for a re-run of already-reviewed PRs.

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
2. **openstack-operator** — bumped next, with its lib-common requires pinned
   to the lib-common PR commit and `Depends-On: <lib-common PR>`
3. **All service operators** — dispatched in parallel after
   openstack-operator, with their lib-common requires pinned to the same
   commit and `Depends-On: <openstack-operator PR>`
4. **renovate-config** — global constraints, must be last

Rationale: service operator CI runs against openstack-operator, so the
openstack-operator PR must exist and be wired into the Zuul queue via
`Depends-On` before service operator PRs can pass CI. This ordering is
**not** the same as "operators first, openstack-operator last" — do not
parallelize openstack-operator with the service operators.

`renovate-config` is not involved in the wiring; it does not depend on any
of the PRs.

### When `--repos` IS provided

Process **only** the listed repos, in the order given. No automatic
injection of lib-common, openstack-operator, or renovate-config.

- lib-common replace directives are conditional: the agent checks each
  repo's go.mod for lib-common imports. If found AND lib-common exists
  locally on the bump branch, add replace directives. If not referenced,
  skip replaces.
- **Wiring caveat:** `--repos` does not carry the Stage 1/2 → Stage 3
  handoff. With `--repos`, `lib_common_ref` and `depends_on` are only set
  when the user explicitly supplied them (`--depends-on`, or a lib-common
  stage happened in the same run). Listing service operators without
  listing lib-common and openstack-operator produces PRs with **no**
  `Depends-On` footer and no lib-common pin — review them manually before
  pushing, or run the default (staged) flow instead.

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

## Cross-Repo Wiring (lib-common pin + Depends-On)

The fleet bump is a **chain**, not a fan-out: each stage's output (a commit
SHA and, in `--pr` mode, a PR URL) is the next stage's input. Do not
parallelize openstack-operator with the service operators.

### Stage 1 — lib-common

```
branch: ocp-{version}-bump
PR:     https://github.com/openstack-k8s-operators/lib-common/pull/{n}
```

Capture `LC_PR_URL`, `LC_SHA`, and derive the require version:

```
LC_PR_URL=<url>          # from gh pr create
LC_SHA=$(git -C {base_path}/lib-common rev-parse HEAD)

# Pseudo-version, byte-for-byte the form used in the 4.20 precedent
# (v0.6.1-0.20260717092345-ab1ee7b97c67). Reuse the base from an existing
# require in openstack-operator so the module path stays consistent:
LC_BASE=$(grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+-0\.' \
  {base_path}/openstack-operator/go.mod | head -1)
LC_STAMP=$(date -u -d "@$(git -C {base_path}/lib-common show -s --format=%ct HEAD)" +%Y%m%d%H%M%S)
LC_PSEUDO_VERSION="${LC_BASE}${LC_STAMP}-${LC_SHA:0:12}"
```

Do **not** try to obtain it with
`go list -m github.com/openstack-k8s-operators/lib-common/modules/common@${LC_SHA}`:
the branch lives on the contributor's fork, so that lookup normally fails
with `unknown revision`. The deterministic form above is what the 4.20 bump
committed and it resolved in CI because the `Depends-On:` footer puts the
lib-common PR into the same Zuul queue.

Committed wiring uses a **versioned require**, never a local path replace:

```
require github.com/openstack-k8s-operators/lib-common/modules/{name} ${LC_PSEUDO_VERSION}
```

Accepted precedent: commit `13cd9c64` (openstack-operator, OCP 4.20 bump)
and `683cc0ae` (nova-operator, same bump) both move every
`lib-common/modules/*` require to `v0.6.1-0.20260717092345-ab1ee7b97c67`
and add `Depends-On: https://github.com/openstack-k8s-operators/lib-common/pull/717`.

A local-path replace (`=> {lib_common_path}/modules/{name}`) is allowed
**only** for the local build check and must be stripped before the commit —
it cannot land in a PR.

### Stage 2 — openstack-operator

```
branch: ocp-{version}-bump
requires: lib-common/modules/* @ ${LC_PSEUDO_VERSION}
footer:  Depends-On: ${LC_PR_URL}
PR:      https://github.com/openstack-k8s-operators/openstack-operator/pull/{n}
```

`OSOP_PR_URL` from this stage is the dependency for every service operator.
In `--pr` mode, do not start Stage 3 until this PR exists — a draft PR is
sufficient. Without `--pr` only `LC_SHA`/`LC_PSEUDO_VERSION` carry forward.

### Stage 3 — service operators (parallel)

```
branch: ocp-{version}-bump
requires: lib-common/modules/* @ ${LC_PSEUDO_VERSION}
footer:  Depends-On: ${OSOP_PR_URL}
```

Add `Depends-On: ${LC_PR_URL}` as well when the operator imports a
lib-common module whose symbol the bump changes (i.e. whenever the require
bump is not purely cosmetic). Zuul resolves `Depends-On` recursively, so
`OSOP_PR_URL` alone already pulls lib-common in through openstack-operator.

Do **not** add `Depends-On` to `renovate-config`.

### Hold every PR (`do-not-merge/hold`)

Every PR this skill opens is **unmergeable by design**: it pins
`lib-common` to a pseudo-version that exists only because of a `Depends-On`
chain. Merging it into `main` would put a version that does not exist there
into the codebase and break every downstream build, even with green CI.

**The label is the enforcement.** In openstack-k8s-operators, PRs are merged
by `app/openshift-merge-bot` once `openshift-ci[bot]` has applied `lgtm` and
`approved`. The bot refuses to merge any PR carrying a `do-not-merge/*`
label — approvals and green CI do not override it (openstack-operator PR #2173
sits open, non-draft, purely on `do-not-merge/hold`). So apply it at
creation, on **all four stages**, lib-common and renovate-config included:

```bash
gh pr create --draft --label do-not-merge/hold \
  --repo openstack-k8s-operators/{repo} \
  --base main --head {fork_owner}:{branch} \
  --title "Bump dependencies for OpenShift {version}" --body-file <body>
```

- `--label do-not-merge/hold` blocks the merge bot even if the PR is
  approved, lgtm'd and fully green. This is the mechanism that matters.
- Fallback if the label cannot be applied at creation: post a `/hold`
  comment — `openshift-ci[bot]` applies the label (Prow hold plugin), or
  `gh pr edit <n> --add-label do-not-merge/hold`. Never leave a bump PR
  without it.
- `--draft` is belt-and-braces: GitHub refuses to merge a draft PR at the
  API level. Keep bump PRs as drafts during the run, but the label is what
  blocks the bot; a draft alone does not document why.
- The PR body must open with the hold reason, e.g.
  `> **Held (`do-not-merge/hold`).** This PR pins lib-common to
  `{LC_PSEUDO_VERSION}`, which exists only via`Depends-On`. Do not merge
  until the dependency chain has merged and the pin has been refreshed.`
- `--no-hold` disables this; it requires an explicit reason from the user.

The hold is released only by a human (`/unhold`, or removing the label), at
the end of this lifecycle:

1. Review + approve all stages while held; CI validates the chain.
2. Merge **lib-common** (`/unhold` it only).
3. Refresh the pins in the dependents to the *merged* lib-common commit
   (`go get github.com/openstack-k8s-operators/lib-common/modules/{name}@<sha-on-main>`),
   drop the `Depends-On: <lib-common PR>` footer. Squash-merges change the
   SHA, so the old pseudo-version must not be reused.
4. Merge **openstack-operator**, then refresh and release the service
   operators the same way, dropping their `Depends-On: <openstack-operator PR>`.
5. `renovate-config` last.

Never release the hold before the step 3/4 re-pin is pushed: the point is
that no PR carrying a `Depends-On`-only version can be merged.

### If PRs cannot be created

Without `--pr` the skill produces branches and commits only, so no
`Depends-On:` footer can be written — a footer must point at a PR that
exists. In that mode:

1. Run Stage 1, pin Stages 2/3 requires to `${LC_PSEUDO_VERSION}`, but
   **omit** the `Depends-On:` footer lines from the commits.
2. Report, for each repo, the exact footer line it will need:

   ```
   openstack-operator: Depends-On: <lib-common PR url>
   <service operator>: Depends-On: <openstack-operator PR url>
   ```

3. Once the PRs exist, add the footers with `--amend-message` (or amend by
   hand) — no other change is needed.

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
pr_flow: {true/false}
hold_prs: {true/false}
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

3. For the default repo list, execute the four stages strictly in order:
   lib-common (sequential) -> openstack-operator (sequential) ->
   service operators (parallel) -> renovate-config (sequential).
   With `--pr`, each stage is pushed and its draft PR opened before the
   next stage starts, because Stage 3 needs
   `Depends-On: <openstack-operator PR>` and Stages 2/3 need the
   lib-common commit for their require pin.
   Every PR must carry `do-not-merge/hold` — it is what stops
   `openshift-merge-bot` from merging a pseudo-version that does not exist
   in `main`; verify the label after each `gh pr create`.
   See "Cross-Repo Wiring" for the exact values to carry forward.
   For --repos: process in the order listed above.

4. Carry these values between stages: `LC_SHA` and `LC_PSEUDO_VERSION`
   from Stage 1 (always required), plus `LC_PR_URL` from Stage 1 and
   `OSOP_PR_URL` from Stage 2 (required in `--pr` mode). If a required
   value is missing, stop and report — do not run Stage 3 with an unwired
   pin.

5. After all agents complete, write the report to report_path.

6. Print the final message:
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
{if lib_common_ref:}lib_common_ref={lib_common_ref}
{if depends_on:}depends_on={depends_on}
{if skip_replace:}skip_replace=true
{if allow_go_bump:}allow_go_bump=true
{if crd_schema_version:}crd_schema_version={crd_schema_version}"
)
```

`lib_common_ref` and `depends_on` are only populated when the user
supplied them (`--depends-on`, or a lib-common/openstack-operator stage
ran earlier in the same invocation). The staged handoff is not automatic
in `--repos` mode — see the wiring caveat under "Repo List and Processing
Order".

If `--pr` is set, push and open the PR for each repo with
`--label do-not-merge/hold` (same rule as the staged flow: never leave a
bump PR unheld, since its lib-common version is not on `main`).

#### When `--repos` is NOT provided: full orchestrated execution

If `--no-service-operators` is set, run Steps 2 and 3 only, then jump to
the report (skipping Steps 4 and 5).

##### Step 2: Bump lib-common (sequential) — Stage 1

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

Then, in the main conversation (not the agent):

```bash
cd {base_path}/lib-common
git push -u origin {branch}
gh pr create --draft --label do-not-merge/hold --repo openstack-k8s-operators/lib-common \
  --base main --head {fork_owner}:{branch} \
  --title "Bump dependencies for OpenShift {version}" --body-file <body>
LC_PR_URL=$(gh pr view --repo openstack-k8s-operators/lib-common --json url -q .url)
LC_SHA=$(git rev-parse HEAD)
LC_BASE=$(grep -oE 'v[0-9]+\.[0-9]+\.[0-9]+-0\.' {base_path}/openstack-operator/go.mod | head -1)
LC_STAMP=$(date -u -d "@$(git show -s --format=%ct HEAD)" +%Y%m%d%H%M%S)
LC_PSEUDO_VERSION="${LC_BASE}${LC_STAMP}-${LC_SHA:0:12}"
```

Without `--pr`: skip the push/`gh pr create` lines, leave
`LC_PR_URL`/`OSOP_PR_URL` empty, keep `LC_SHA`/`LC_PSEUDO_VERSION`, and
have the agents omit the `Depends-On:` footers. Report the footer lines the
user must add once the PRs exist. If failed, ask whether to continue or abort.

##### Step 3: Bump openstack-operator (sequential) — Stage 2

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
lib_common_ref={LC_PSEUDO_VERSION}
depends_on={LC_PR_URL}
{if skip_replace:}skip_replace=true
{if allow_go_bump:}allow_go_bump=true
{if crd_schema_version:}crd_schema_version={crd_schema_version}"
)
```

`lib_common_ref` is the lib-common **version string** (pseudo-version) that
every `lib-common/modules/*` require is set to; `depends_on` appends the
footer to the commit message. Both must be present — do not rely on the
local-path replace, which is stripped before commit.

With `--pr`: push and open the PR (draft is enough) and capture:

```bash
git push -u origin {branch}
gh pr create --draft --label do-not-merge/hold --repo openstack-k8s-operators/openstack-operator \
  --base main --head {fork_owner}:{branch} \
  --title "Bump dependencies for OpenShift {version}" --body-file <body>
OSOP_PR_URL=$(gh pr view --repo openstack-k8s-operators/openstack-operator --json url -q .url)
```

Do not proceed to Stage 3 until `OSOP_PR_URL` exists (in `--pr` mode).
Without `--pr`, `depends_on` is empty and the footer is omitted. If Stage 2
fails, ask whether to continue or abort — Stage 3 depends on it.

##### Step 4: Bump all service operators (parallel) — Stage 3

Dispatch one agent per operator simultaneously, **after** the
openstack-operator PR exists:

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
lib_common_ref={LC_PSEUDO_VERSION}
depends_on={OSOP_PR_URL}
{if skip_replace:}skip_replace=true
{if allow_go_bump:}allow_go_bump=true
{if crd_schema_version:}crd_schema_version={crd_schema_version}"
)
```

If an operator's bump changes lib-common symbols it consumes, add
`depends_on={LC_PR_URL}` as a second footer line. Any URLs the user passed
with `--depends-on` are appended after it, one line each.

Wait for all agents. With `--pr`, push each branch and open each PR:
`git push -u origin {branch}` then
`gh pr create --draft --label do-not-merge/hold
--repo openstack-k8s-operators/{repo_name} --base main --head {fork_owner}:{branch}`.
Verify each PR carries `do-not-merge/hold` before
moving on. Then present summary table:

```
## Operator Bump Results

| Repo | Build | Lint | Test | Code Fixes | PR |
|------|-------|------|------|------------|----|
| keystone-operator | PASS | PASS | PASS | 0 | #123 |
| ... | ... | ... | ... | ... | ... |
```

##### Step 5: Bump renovate-config (sequential) — Stage 4

No cross-repo wiring: renovate-config gets no `Depends-On` footer and no
lib-common pin. It is bumped last only because it encodes the fleet's
version bounds.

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
{format: status, files, code fixes, build/lint/test, PR url, Depends-On lines}

### renovate-config
- **Status:** PASS/FAIL
- **Changes:** {constraint updates}

## Cross-Repo Wiring

| Stage | Repo | Branch | PR | Depends-On | Hold |
|---|---|---|---|---|---|
| 1 | lib-common | {branch} | {LC_PR_URL} | — | do-not-merge/hold |
| 2 | openstack-operator | {branch} | {OSOP_PR_URL} | {LC_PR_URL} | do-not-merge/hold |
| 3 | {operator} | {branch} | {PR} | {OSOP_PR_URL} | do-not-merge/hold |

lib-common pin (all stages 2 and 3): `{LC_PSEUDO_VERSION}`

All PRs carry `do-not-merge/hold`, which stops `openshift-merge-bot` from
merging them. The pinned version is only reachable through the `Depends-On`
chain — merging any of these PRs as-is would put it in `main`. Release only
after re-pinning to the merged lib-common commit.

## Summary

| Repo | Build | Lint | Test | Code Fixes | PR | Hold |
|------|-------|------|------|------------|----|------|
| lib-common | PASS | PASS | PASS | 0 | #774 | do-not-merge/hold |
| ... | ... | ... | ... | ... | ... | ... |

**Total:** {N} repos processed, {M} passed, {F} failed
**All PRs held:** yes/no — `do-not-merge/hold` on {N} PRs

## Next Steps

Every PR is held by design: none may merge while it carries a
`Depends-On`-only lib-common pseudo-version.

1. Review: `cd {base_path}/{repo} && git log --oneline -1 && git diff HEAD~1 --stat`
2. Let CI validate the chain with all stages open, as drafts, held.
3. Merge lib-common: mark it ready, drop its hold, merge, then re-pin the
   dependents to the **merged** commit
   (`go get ...lib-common/modules/{name}@<sha-on-main>`) and drop
   `Depends-On: <lib-common PR>` — a squash-merge changes the SHA, so the
   pre-merge pseudo-version is dead.
4. Merge openstack-operator, re-pin and release the service operators the
   same way, dropping their `Depends-On: <openstack-operator PR>`.
5. renovate-config last.
6. Never merge a PR whose only justification for its lib-common version is
   a `Depends-On` footer — that version is not in `main`.
```

### Final Message (MANDATORY)

After writing the report, the caller MUST print:

```
OCP {version} bump complete. {M}/{N} repos passed, {F} failed.
Full report: {report_path}
```
