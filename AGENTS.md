# Project development and team collaboration

Project type: Team · Policy language: English (EN)

Template source: `AGENTS EN.md` at the root of `TimePineapple/codex-team-standards`. Save it as `AGENTS.md` at the root of the target project.

This file applies to developers and agents working in this repository. Follow the version reviewed and merged by the project. Personal settings may supplement team requirements but cannot replace them. Respect host permissions and repository protections.

## 1. Project facts and setup

The designated maintainer introduces this file on a separate branch. Complete the table before merging. Mark unverified items as pending and explain their impact. Explain why any exclusions do not apply. If root instructions exist, compare them first. Preserve local constraints and integrate changes only with authorization. Never overwrite existing instructions automatically or commit personal settings, credentials or machine-specific absolute paths.

| Item | Maintainer's entry |
|---|---|
| Upstream policy and pinned commit SHA | `TimePineapple/codex-team-standards` · `AGENTS EN.md` · `bf8ec7d69f6936c6ca885f65ccc9695ea8c502bc` |
| Goals, entry points and module boundaries | The [single-file Windhawk mod](native-minimize-animation-fix.wh.cpp) corrects minimize destinations for uncombined taskbar buttons while preserving native animation. See [architecture](docs/ARCHITECTURE.md) and [technical analysis](docs/TECHNICAL_ANALYSIS.md). |
| Toolchain, versions and installation sources | Use Windhawk as described in the [installation guide](README.md). The [test report](docs/TEST_REPORT.md) records Windhawk 1.7.3 and bundled Clang 20 for historical builds. Confirm the active toolchain before testing. Local planning uses Planning with Files 3.35.0. ECC workflows are available through the host when installed. |
| Working directory, build commands and output paths | Start in the repository root. In the Windhawk editor, replace `mod.wh.cpp` with the complete root source and select **Compile Mod**. Use the compiler options in the source header. Windhawk manages the installed output. Keep local experiments under `.agent_tmp/<task-id>/`. |
| Targeted tests, static checks and required CI | Use the [test plan](docs/TEST_PLAN.md) and record results by build in the [test report](docs/TEST_REPORT.md). Run `git diff --check` and check links for documentation edits. Required CI checks are pending verification on GitHub. |
| Coding conventions, stable interfaces and compatibility | Preserve the Windhawk metadata, native animation and original rectangle fallback. Check HWND identity, one visible match, taskbar ownership and screen coordinates before writing the two `POINTS`. Use the source and test report for version-specific compatibility. |
| Protected branches, owners and approvals | Use a separate branch and a reviewed PR for `main`. Branch protections, policy owners and required approvals are pending verification. Confirm them before merging. |
| Task tracker, shared task record and handoff location | Follow the [handoff guide](docs/HANDOFF.md). Keep the existing `minrect` ledger in `.agent_tmp/minrect/` and new complex task records in `.planning/<task-id>/`. Confirm access before transfer. A shared tracker is pending confirmation. |
| Runtime, data isolation and permission boundaries | The mod runs in `explorer.exe` on x86-64. Use non-sensitive test windows. Confirm permission before replacing the editor copy, loading the mod, restarting Explorer or performing desktop tests. Protect existing user changes. This policy adoption excludes README.md and the root C++ source. |

Verify details against project documentation, scripts and configuration. Link existing policies with relative paths. Confirm the team permits distribution before importing private template content. Once adopted, the project's root AGENTS.md provides the instructions without requiring upstream access. Do not ask again when team status is already confirmed.

## 2. Development and file protection

- Read applicable root and nested instructions. Check the workspace, branch, HEAD, staged, unstaged and relevant untracked changes. Read-only tasks create no files. Protect others' work. Never force a rollback or overwrite, move or delete files without permission.
- Diagnose, fix and verify simple defects directly. For cross-module work, migrations, critical interfaces or high-risk changes, identify goals, impact, owners, acceptance criteria and any migration or rollback steps. Obtain required plan approvals before implementation.
- Use approved tools. Select the appropriate ECC workflow when available. Report missing dependencies and use equivalent steps where possible. Do not claim independent review without evidence. Identify root causes, update tests for behavior changes and never weaken valid expectations to pass checks.
- Keep temporary output in the task's exclusive `.agent_tmp/<task-id>/` directory and out of commits. Clean up only disposable files known to have been created in this run. Verify each resolved path and owner. Never delete entire directories, follow links during cleanup or bulk-delete elsewhere. Protect task records, handoffs, acceptance evidence, user files, tracked files and files of unknown origin.
- Keep credentials, sensitive data and unauthorized private material out of external searches, logs, PRs and shared records. Redact evidence and link to controlled locations when needed.

## 3. Ownership and handoffs

- Assign each parallel task a distinct ID, owner, branch and PR where applicable. Define module and file ownership and dependencies. Prefer separate worktrees. Pause overlapping edits during conflicts, compare both changes, agree on merge order and retest.
- Maintain one authoritative record per complex task. Prefer the project's shared location. The owner or lead agent maintains it. Others report progress and evidence. With Planning with Files (PWF), resolve the task using the installed version and verify PLAN_ID and the target path. Pause affected writes if ownership is unclear.
- When local and shared plans coexist, exclude only specific local task directories. Check that Git can discover new shared files. Never ignore the entire mixed-use `.planning/` directory or commit private plans.
- At assignment, dependency changes, verification, blockers, handoff, review and merge, update the owner, branch, commit, material uncommitted changes, acceptance status, evidence and next action. Reference the authoritative record from the tracker and PR.
- The outgoing owner synchronizes changes and stops writing. The recipient verifies the task, branch, PR, workspace and access to the record and uncommitted work. A local path alone is insufficient. Mark the transfer pending until the recipient confirms takeover.

## 4. Branches, pull requests and review

- Use identifiable task branches. Merge into shared branches through PRs without direct commits. Where PRs are unavailable, use the repository's approved equivalent review process. Verify authority separately for commits, pushes, opening PRs, merges and releases.
- Describe purpose, scope, key changes, linked tasks, actual checks, unverified items and risks. For interface, dependency or data changes, explain compatibility, migration and rollback where needed. Exclude unrelated refactoring, formatting and tool upgrades.
- Maintain CODEOWNERS or equivalent assignments for critical directories and policy files. Enable corresponding platform approvals. Changes to public interfaces, core architecture, security boundaries, data structures or critical business logic require at least one human reviewer outside the primary implementers.
- Agents may not approve PRs they substantially implemented. Agent reviews are advisory. Resolve feedback or have an authorized maintainer document accepted risks. Required platform approvals still apply.

## 5. Verification and merge

- Reuse existing tools. Check commands, indirect calls, isolation and output paths. Run the smallest authorized local build and targeted tests. A successful build establishes buildability only for that configuration. Distinguish static analysis, compilation, offline tests, simulation and hardware results.
- Follow configured policy, formatting, static analysis, test, build, security and diff checks as applicable. Documentation changes may use lighter checks when allowed. Retest the original defect, add focused security review where relevant and report measured coverage.
- Separate local and CI results. Record the commit SHA, check name, status and run link for CI. Distinguish failed, skipped, unrun and unknown results. Never claim a required check passed without valid evidence for the current commit.
- Meet branch protections, required checks and approvals before merging. Never bypass protections, remove necessary tests, lower thresholds or hide failures. Only authorized maintainers may apply formal emergency exceptions. Record the reason, impact, owner and verification deadline.
- CI grants no additional local permissions. Verify authorization for deployments, releases, production access, shared data writes, migrations, firmware flashing, hardware actions and destructive operations, including before triggering automation that performs them.

## 6. Tool versions and policy upgrades

- Track the root AGENTS.md, shared skills, templates, CI configuration and required tool inventory in Git. Record versions, sources and compatibility requirements for adopted tools such as ECC, PWF and RTK. Mark optional tools. Prefer immutable commits or verified releases.
- When consistent behavior matters, verify loaded versions, available entry points and required hooks. The inventory states expectations only. Report discrepancies and pause affected steps if a required check depends on them. Never change versions or global settings without authorization.
- Submit policy and tool upgrades through a separate PR. Compare the pinned source with the candidate and preserve project additions. Explain changes, compatibility, migration, verification and rollback. Adopt the baseline after review and merge. Do not follow upstream automatically during routine work.
- For changes to root AGENTS.md, nested instructions, `.agents/skills/`, `.codex/`, templates, version lists, CI or check scripts, verify syntax, metadata, entry points, references, duplication, conflicts and compatibility. Validate scripts in isolation and test behavioral changes in a test project.
- Maintainers periodically review rules, ownership, versions and actual platform settings. Report missing protections, approvals and automated checks. This document alone cannot establish that they are active.
