# Engineering workflow

WOS keeps product assurance proportional to the changed paths. GitHub owns merge
policy. CI does not interpret Issues, review prose, approval comments or rulesets.

## Human goal, Codex delivery, Human merge

1. **Human** gives Codex a goal and owns product, scope and safety decisions.
   The repository owner retains merge, release and production authority.
2. **Codex** confirms scope and acceptance criteria, selects the risk lane, and
   owns planning, implementation, validation, review, corrections and PR
   evidence. Use one branch and one draft PR by default. Record the brief
   (goal, scope, acceptance criteria, validation, lane and expected production
   gate map) in the PR or its linked Issue. The map may reference the code at
   the exact base SHA when all states must be preserved. Reuse an existing
   Issue when it defines the task; a direct brief is sufficient for new work
   without an Issue.
3. **Human** accepts the result. The repository owner may squash-merge or
   explicitly authorize Codex to squash-merge the verified head. Resolve
   review threads and let GitHub enforce its native ruleset. When merging on
   authorization, require the approved head to match and confirm the actual
   merged commit. ChatGPT handoffs are optional for routine delivery.

### Fast and Controlled lanes

Choose by the behavior and authority a change can affect. CI profiles remain
path-selected and independent of the lane.

- **Fast** covers bounded changes such as copy, ordinary docs, narrow UI work,
  or small fixes outside safety-critical behavior. The Codex lead can verify
  these with focused checks and self-review.
- **Controlled** covers changes that can affect order or item ownership,
  monetary totals, tax, stock, privacy, permissions, persistence or migration,
  locking or concurrency, recovery, production gates, or repository safety
  controls. Before implementing the affected behavior, record the approach,
  invariants, relevant scenarios, and evidence in the existing Issue or draft
  PR. Resolve technical issues within the task and ask Human about material
  changes to product scope or safety. Promote Fast work to Controlled when
  discovery exposes one of these risks.

A fresh, source-read-only Independent Codex Reviewer is required for CRITICAL
changes and safety-control changes (CI coverage, distribution, release
validation, workflow or merge policy), including when CI selects FAST. Use an
isolated worktree or clean checkout. Give the reviewer the task, complete diff,
invariants, and relevant evidence. Record the review against the exact PR head
and fix blocking findings in the same PR. If the head changes, rerun affected
checks, obtain current-head Required CI, and have the independent reviewer
assess the delta and affected invariants when review is required. Self-review
does not meet the independent-review requirement.

### Continue existing work

Resolve short commands such as `Run`, `Continue`, `Review`, `Fix`, `Verify`,
and `Status` from the current task and GitHub. Read the applicable Issue,
PR conversation and review submissions, branch, exact head, checks and open
findings before resuming. Preserve existing scope, Human decisions, unresolved
findings and task-specific authority. If current records cannot resolve a
material ambiguity, identify what is missing before acting. Route a legacy
`Finalize` request to the current PR handoff and confirm owner authorization
for the verified head before any merge. Legacy handoff records provide context
and never grant new merge or release authority. `Technical Review` still routes
to an independent reviewer.

### Hand off the verified PR

Keep the PR in draft until implementation, required review and CI are complete.
Record the lane, scope, current head, local and runtime evidence including any
limitations, native Required CI, and applicable review and corrections in the
PR. Resolve blocking findings and review threads, mark the verified PR ready,
and record one `READY_FOR_HUMAN_MERGE` handoff. A changed head invalidates
the prior handoff and merge authorization. Record updated evidence before
issuing a new handoff. Merge requires owner authorization for the new head.

End a task-state handoff with exactly one copy-ready hint in the PR and in the
user-facing response when there is a next action. The hint grants no authority.

- `Next: Human - Merge PR #<N>` after `READY_FOR_HUMAN_MERGE`.
- `Next: Human - Decide <task or PR>` when a Human-owned decision blocks work.
- `Next: Codex - Continue <task or PR>` when Codex work remains.

## One Required CI

`.github/workflows/ci.yml` runs on every `pull_request` to `main`, including drafts.
It checks the native merge ref. The sole protected context is **Required CI** from
GitHub Actions. It runs even when dependencies fail and accepts only the expected
successful jobs (or the explicitly unused FAST runtime jobs). No normal PR needs
a dispatch, a special ready-for-review event or a machine approval comment.

`.github/scripts/select-ci-profile.py` uses this ordered path table; the highest
matching profile wins. Rename detection is disabled so both paths are checked.

| Paths | Profile | Evidence |
| --- | --- | --- |
| `.github/**`, `docs/**`, `tests/**`, `AGENTS.md`, `.gitignore`, `.wp-env.json`, `package.json`, `package-lock.json` | FAST | Workflow/shell/Python syntax, profile and distribution/digest contracts, product-suite inventory. No WooCommerce environment. |
| `css/**`, `languages/**`, `readme.txt`, `changelog.txt`, `inc/backend/class-wcos-premium-upsell.php`, `inc/backend/yoohw-woo-settings-tabs-reorder.php`, `js/post-action-tip.js` | STANDARD | FAST plus PHP 8.3 lint/unit, static product and JS tests, focused integration/sentinels in HPOS. |
| All other paths, including `.distignore`, entrypoint, remaining PHP/JS, domain, controllers, persistence, stock, money, recovery, migration and gates; empty/ambiguous input | CRITICAL | FAST plus PHP 7.4/8.1/8.3 lint/unit, product static/JS tests, critical integration union in legacy/HPOS/HPOS-sync, genuine legacy upgrade and HPOS concurrent workers. |

CRITICAL conservatively treats the transaction domains as coupled; it preserves
the accepted deep/financial/sentinel union. `tests/ci/integration-suites.tsv` lists
the profiles for each existing suite. `tests/runtime/` retains the product checks
formerly embedded in CI: production activation/gates, genuine 1.4.11 fixture,
lease exclusion and simultaneous strategy/Return/Bulk Return operations. The
Merge service runner invokes each crash and replay window in a separate process.

Local work runs focused checks from the active plugin worktree. The full storage
matrix belongs to CI unless reproducing a specific storage defect. Useful commands:

```sh
bash .github/scripts/run-fast.sh
bash .github/scripts/run-static.sh
bash .github/scripts/run-runtime.sh STANDARD hpos
```

## Product identity and release certification

`stage-distribution.sh SOURCE DESTINATION` applies the existing `.distignore` via
rsync. Both validation and hashing use that exact staged tree. `product-tree.py
STAGED_DIRECTORY` emits **PRODUCT_TREE_SHA**: SHA-256 over a version prefix and
byte-sorted relative file paths plus file bytes, each framed with an eight-byte
big-endian length. Links/special entries and an empty tree are rejected. Empty
directories, file modes and timestamps do not affect distributable file contents.
No ZIP is needed. `REPO_HEAD_SHA` records provenance, not product identity.

`.github/workflows/release-cert.yml` is the sole manual certification entry point.
Use it only after explicit release-candidate/freeze authority, with the frozen
`product_tree_sha` and selected revision. It verifies the digest, PHP 7.4/8.1/8.3,
WooCommerce 11.0.1 on runtime PHP 8.3 in all three storage modes, the complete
release inventory, genuine public 1.4.11 baseline
`e1d8aeb8eff38f4ce69dad1a08993e17521c6359`, concurrent workers and distribution
validation. **Artifacts=0:** logs and the run summary hold the certificate; there
is no archive upload, tag, publication or deployment. RELEASE_CERT never serves
as a normal PR profile and is not repeated on every CRITICAL PR.

A successful certificate remains product-valid across excluded repository-only
changes when PRODUCT_TREE_SHA is identical. A product change needs certification
of its new tree. Changes to tests may warrant new evidence if they expose a gap;
repository SHA drift alone does not invalidate the product certificate.

Merge permission never grants release permission. Version changes, package
creation, release freeze, tags, GitHub/WordPress.org publication and deployment
each need explicit task/release authority. WOS-REL-001 follows the exact scope
and authority recorded on [Issue #55](https://github.com/yoohwz/wc-order-splitter/issues/55).

## Operator handoff

Release-only preparation, Human-gated WordPress.org publication and read-only
recovery are documented in [releasing.md](releasing.md). These manual workflows
do not add normal PR merge requirements or replace RELEASE_CERT. Publisher
bootstrap changes excluded control-plane files only; publication still requires
its own owner authority and the production Environment gate.

Before any release Prepare dispatch, Codex must stage/validate the candidate and
run pinned-equivalent Plugin Check locally, then fix/classify findings and hand
off exact source/product identities plus raw, policy-accepted and blocking ERROR
counts. Complete normal CI, Independent Review and the Human handoff under this
workflow. Changed product bytes need a fresh explicitly authorized RELEASE_CERT
before publication authority is rebound. GitHub Prepare remains the independent
fail-closed check. See the exact WOS policy and local recipe in
[releasing.md](releasing.md).
