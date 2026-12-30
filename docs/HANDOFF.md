# Team onboarding and handoff

## Adopt the English team standard

Use the local Codex instructions in Chapter 7 for onboarding. The project standard belongs in [AGENTS.md](../AGENTS.md). This guide covers the repository-specific workflow.

1. Confirm the responsible maintainer, authorized branch and write scope. Obtain permission to distribute the private template to the target repository and its readers. If visibility is public or unknown, confirm that permission covers public distribution.
2. With permission, use read-only GitHub access to resolve the default branch commit of TimePineapple/codex-team-standards. Reuse the verified pin for subsequent reads. Fetch only the root file `AGENTS EN.md` at that commit. Verify the repository, commit, English marker and nonempty UTF-8 content. If any check fails, record the blocker and continue independent work.
3. On the approved branch, create the root AGENTS.md exclusively if absent. If a file already exists, compare it with the candidate and preserve project requirements. Obtain authorization for the replacement. Read back the result and verify the source SHA and project facts.
4. Obtain separate authorization for staging, committing, pushing, opening a PR and merging. Apply branch protection, required reviewers and checks. Record local checks and CI runs separately, with the commit and run ID for CI.

## Establish the working copy

From the repository root, run these read-only checks in PowerShell. Compare the results with the handoff before editing.

```powershell
git rev-parse --show-toplevel
git status -sb -uall
git rev-parse HEAD
git diff --cached --stat
git diff --stat
git show HEAD:native-minimize-animation-fix.wh.cpp | Select-String '@version'
Select-String -Path .\native-minimize-animation-fix.wh.cpp -Pattern '@version'
git hash-object -- native-minimize-animation-fix.wh.cpp
```

Use the source version and Git blob to identify the input. Check the Windhawk editor copy and the version loaded in Explorer separately. Record unknowns when the evidence is missing.

## Resume a task

| Task | Location | Action |
| --- | --- | --- |
| Existing minrect task | .agent_tmp/minrect/ | Read the original ledger and preserve its evidence. |
| New complex task | .planning/<task-id>/ | Use the task ID supplied by the owner and verify the resolved path. |
| Simple change or read-only review | Current conversation | Follow the applicable local instructions. |

For a new complex task, run the installed Planning with Files init-session.ps1 once with a descriptive name. Record the returned PLAN_ID. Verify that local exclusions cover only the intended private records. For a missing ledger, request the original files and verify the owner before resuming. A shared pointer or timestamp alone cannot identify the task.

For a named task, set PLAN_ID to the confirmed ID and PWF_SKILL_DIR to the local skill directory. Run the following from the repository root.

```powershell
if (-not $env:PLAN_ID -or -not $env:PWF_SKILL_DIR) { throw 'Set PLAN_ID and PWF_SKILL_DIR first.' }
$env:PWF_PLAN_ROOT = (Get-Location).Path
$pwf = Join-Path $env:PWF_SKILL_DIR 'scripts'
$dir = & "$pwf/resolve-plan-dir.ps1"
$expected = Join-Path $env:PWF_PLAN_ROOT ".planning/$env:PLAN_ID"
if ($LASTEXITCODE -ne 0 -or $dir -ne $expected) { throw 'Check the task ID and working tree.' }
Get-Content "$dir/task_plan.md", "$dir/findings.md"
Get-Content "$dir/progress.md" -Tail 20
& "$pwf/check-complete.ps1" -Validate -PlanFile "$dir/task_plan.md"
```

For minrect, use a separate session with PWF_SKILL_DIR set and no other task binding. The checker validates the ledger structure.

```powershell
$pwf = Join-Path $env:PWF_SKILL_DIR 'scripts'
$dir = (Resolve-Path -LiteralPath '.agent_tmp/minrect' -ErrorAction Stop).Path
Get-Content "$dir/task_plan.md", "$dir/findings.md"
Get-Content "$dir/progress.md" -Tail 20
& "$pwf/check-complete.ps1" -Validate -PlanFile "$dir/task_plan.md"
```

## Verify and hand over

Read the current goal, acceptance criteria and next action. Compare the latest evidence with the actual code. Use the [architecture](ARCHITECTURE.md) and [technical analysis](TECHNICAL_ANALYSIS.md) for design context. For a behavior change, select cases from the [test plan](TEST_PLAN.md) and record observations by build in the [test report](TEST_REPORT.md). Confirm authorization before changing the editor copy, loading the mod or operating the desktop.

Update the existing ledger when a change, result, phase or next action changes. Review it before pausing, switching worktrees or handing over.

| File | Record |
| --- | --- |
| task_plan.md | Current phase, verified acceptance criteria and one next action. Mark the task complete when all criteria are met. |
| findings.md | Reusable conclusions, scope and supporting evidence. |
| progress.md | Worktree, branch, HEAD, staged and unstaged changes, relevant untracked files, build identity, results, evidence paths and blockers. |

Distinguish failed, skipped, unrun and unknown checks. Share the task ID, ledger path, changes and evidence through the approved channel. The outgoing owner stops writing. The incoming owner verifies access and the working copy before taking over. Keep the handoff pending until confirmed.
