# Process

> Primary documentation language: Chinese · [中文](./PROCESS.md)

This document defines the complete path from an idea to a release. Models must follow it in order; a red state at any step blocks the next one.

## Roles

- Human: decides what to build, reviews and approves pull requests, decides the version, and applies labels, merges and creates tags by default; the one-time delegation below defines when execution can be delegated.
- Model: reads the docs, opens a branch, writes implementation and tests, runs the gate, opens the PR, fixes red lines, and maintains the bilingual docs and CHANGELOG.

## The full path of one change

1. Read [AGENTS.en.md](./AGENTS.en.md) and [docs/gates.en.md](./docs/gates.en.md); identify the change type and its blast radius.
2. Branch from the latest main, with a type prefix in the branch name.
3. Change code, tests, bilingual docs or CHANGELOG in the same commits.
4. Run the gate locally and push only when everything is green; a plugin repository uses the command published by the center and never copies scripts.
5. Open the PR, tick every template item, and explain the motivation and how it was verified.
6. After `ci / ci-ok` and `pr-guard / guard` are green and the labels are present, a maintainer merges by default or delegates the exact merge as described below. Handle the branch afterward under repository rules.

The gate reads labels from the GitHub API at run time (`DSH_CI_PR_LABELS` exists only for tests), so a rerun sees a label added after the original event; the PR body is fetched live too, so fixing the checklist and rerunning is enough. When that lookup fails in CI the gate fails instead of falling back to the stale event snapshot. The `--pr` checks run in their own `.github/workflows/pr-guard.yml` (check name `pr-guard / guard`), decoupled from the six-cell verify matrix: changing labels or the PR description reruns only that light job and the matrix no longer runs for nothing. After `ci-change` or `human-approved` is added, or the PR description is edited, the caller's `.github/workflows/ci-rerun.yml` reruns the existing `pr-guard` run on the same commit instead of opening a new one: a rerun is a new attempt of the same run, its check runs are replaced in place, and the SHA keeps exactly one status. The ruleset therefore never sees two check suites and cannot report BLOCKED. Callers' `ci.yml` and `pr-guard.yml` no longer listen to `labeled` / `unlabeled`, and no empty commit is needed to retrigger CI; events other than `opened` / `synchronize` never start verify again. `ci-rerun.yml` runs on `pull_request_target`: a fork PR's `pull_request` token is read-only and cannot request `actions: write`, while this workflow never checks out PR code and only calls the API from the trusted context. The split is an opt-in migration: `ci.yml` passes `with: separate-guard: true` and `pr-guard.yml` runs the guard alone; an un-migrated caller omits the switch, keeps the guard inside `reusable-ci.yml` with unchanged behaviour, and the gate only prints a migration hint. When migrating, change `pr-guard.yml`, `separate-guard: true`, and the `ci-rerun.yml` target together.

```bash
git switch main
git pull --ff-only
git switch -c feat/my-change
```

## Branches and commits

- Allowed prefixes: `feat/`, `fix/`, `chore/`, `docs/`, `refactor/`, `test/`, `release/`.
- Write commit messages in the imperative mood, one sentence per change; one PR does one thing.
- Version bumps, tags and npm publishing happen only through the release flow; models never release on their own.

## When CI fails

- Read the `fix:` hint on each failing line and fix the root cause; never edit the gate to get around it.
- Never add `.only`, `.skip`, `@ts-ignore` or `eslint-disable`.
- Changes to a caller workflow, `ci.config.json`, the schema or center policy need maintainer approval and the `ci-change` label; an agent may only apply it under one-time authorization.
- If it keeps failing, document every attempt in the PR and hand it to a human instead of retrying silently.

## Version and release

1. Bump the version on a `release/x.y.z` branch and add the same version section to both CHANGELOG files.
2. After the release PR enters main using the process above with the existing CI and human approvals, the maintainer creates the tag by default. The tag must match the version. A model may create it only if every condition below is satisfied.
3. The caller `release.yml` invokes the center reusable release workflow, which publishes to npm, creates the GitHub Release and verifies the result.
4. If the npm version exists but the GitHub Release is missing or incomplete, run `release.yml` manually from Actions with the tag; recovery rebuilds only the GitHub Release and never runs `npm publish` again.

```bash
git tag v1.0.0
git push origin v1.0.0
```



### Optional: one-time maintainer delegation

Maintainers retain review, approval, and authorization decisions and act personally by default. The self-hosted center uses its current merged main rules. Downstream repositories use the central version they actually adopt and their local rules, whichever is stricter. Merging central main does not automatically update downstream `@v1`. Only where the effective rules permit it may a verified maintainer supply a verifiable, one-time authorization naming the exact repository, action, and target. Approval does not transfer to a different action or changed target. A model may not approve on behalf of a maintainer, impersonate one, elevate privilege, or bypass protections. Review mode gives feedback only.

- **PR labels**: authorization identifies `owner/repo`, PR number, full head SHA, and named labels. For `ci-change` and `human-approved`, the maintainer actually reviews and explicitly approves the same commit; the agent only applies the specified labels and retains the approver and execution receipt. Verify the PR, head, and labels before and after the write. Stop, report, and require renewed approval if evidence is unavailable, stale, execution is uncertain, or the head changes; a prior label is not evidence of approval for a new head. The current guard only checks label presence; it does not verify delegation for the agent.
- **PR merge**: separately authorize `owner/repo`, PR number, and full head SHA. Before merging, verify genuine human approval, applicable labels, all required checks on that head, and the intended base branch. Use only the protected route with a server-enforced expected head SHA and an allowed merge method. Stop if this precondition cannot be enforced or any status changes or does not match. Read back the merge commit; success consumes the authorization, which does not cover a release tag.
- **Release**: use the separate post-merge version-tag authorization below. Only the official workflow publishes; never substitute another release path. Adoption of the movable `v1` is separately confirmed and published by maintainers under the central release handbook, not inferred from version-tag authorization.

### Optional: one-time release tag authorization

This section covers only version tags in the effective scope above. If the current rules require maintainers to create tags personally, a maintainer still does so.

- After the release PR enters main through the process above with the original human approval and required checks, the repository's verified maintainer must explicitly authorize one proxy creation and retain a verifiable record specifying `owner/repo`, the exact version and tag, and the full SHA of the current merged main commit. PR reviews, `human-approved`, broad permissions, and previous approvals do not authorize this release. Do not trigger a release from a review or unattended task.
- Before creation, verify that the current remote main HEAD is still the approved SHA, the version at that SHA matches the authorization, the existing human approvals and required checks are complete, and the remote tag and GitHub Release do not already exist; if the repository publishes to npm, verify that the same package version does not exist there either. If evidence is unavailable, changes, or conflicts, stop and return to the maintainer. Do not retarget, overwrite, or delete tags, bypass protections, or escalate privileges.
- Use only an already authorized, tag-capable identity and the official protected route to create the specified tag once for that SHA. If no supported route is available, return to the maintainer. Do not run `npm publish` directly or substitute a manual release path. Verify the remote tag target, official workflow outcome, and published artifacts. If creation fails or its outcome is unclear, check the remote state before any retry. Successful creation consumes the authorization; it cannot be reused.

## How reusable workflows take effect

A plugin `.github/workflows/*.yml` is only a caller that points at the center with `@v1`; when the center fixes a bug or adds a check, every repository picks it up on its next CI run with no sync script.

That pin is a contract: models must not switch it to `@main`, copy the gate back into the repository, or delete a caller. `wiring.workflows` rejects all of these.

## Forbidden

- Running `npm publish` on a local machine.
- Copying or hand-editing `ci-gate.mjs`, or vendoring center scripts into a plugin repository.
- Deleting or rewriting the required items of the PR template.
- Force-pushing main, merging around `ci / ci-ok` or `pr-guard / guard`, or merging your own PR while CI is red.
