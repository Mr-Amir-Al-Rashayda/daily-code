# Daily implementation procedure

On December 10, 2026 Amir replaced repeated proposal publication with useful project development. This procedure supersedes the historical proposal-only workflow in PLANNER.md. Read workspace AGENTS.md before every run.

1. Check updates/YYYY-MM-DD.md using the date in Asia/Hebron. If it records a verified publication today, avoid duplicate work. An old plans/ entry does not count as an implementation.
2. Select a bounded improvement to an eligible public project owned by Amir. Inspect current code, tests, relevant integration branches and existing PRs. Check dev as well as main where applicable; main-branch stubs alone do not establish that a feature is unfinished.
3. Exclude nonce-search, Company Brain Local AI, and Zakat in Sure (awshammad04/sure feature/zakat and local worktrees, including other Sure changes that could affect it) until Amir explicitly lifts each restriction. Do not change or inspect protected working trees or settings.
4. Preserve unrelated changes. Use an isolated checkout/branch, implement a real bug fix or usable feature, add meaningful behavioral coverage when appropriate, run the relevant tests and git diff --check, and inspect the final diff. Do not create cosmetic, empty or repetitive commits to manufacture activity.
5. Publish through normal Git pushes with existing authentication, respecting team integration workflows (use a PR when applicable). Never force-push or rewrite timestamps. Verify the remote commit and relevant CI. State clearly if code is only in an unmerged PR.
6. Record only completed, published work in updates/YYYY-MM-DD.md: behavior before/after, repository and branch, commit/PR URL, tests actually run, CI results and any material limitation. Commit and push this factual journal after checking its links. Preserve the historical plans as evidence of proposals, not completed work.
7. If useful work cannot be completed, report the concrete blocker without pretending a proposal is a code change. No paid model APIs or API keys. Use Git, not browser automation, for GitHub work.

The local daily task remains at 23:00 Asia/Hebron. It requires this computer awake and Codex running; the API brief is a separate GitHub Actions workflow.
