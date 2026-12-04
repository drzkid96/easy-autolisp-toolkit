# Agent working rules

## Portfolio-wide agent delivery contract (2026-12-04)

Canonical policy: https://github.com/StreetDesignStudio/streetdesignstudio.github.io/blob/main/docs/quality/agent-orchestration.md . Preserve prior AGENTS.md requirements.

1. Before acting read actual default branch HEAD, relevant source and generators, current PRs/issues, tests, last CI; determine canonical ownership and check other agent activity. One writer per file; independent tasks use separate branches.
2. Convert large ambitions to bounded complete user tasks with explicit acceptance. Maintain the rest as a backlog, prioritize repairing existing PRs, and never relaunch another competing rewrite without evidence.
3. Orchestrator owns outcome; delegate only independent tasks with exact paths, input SHA, tests, stop condition and real available tools. Use simpler execution for mechanical tasks and independent critical review for high-risk deliverables; never invent delegation.
4. Truthfully distinguish `implemented`, `checked`, `committed`, `pr`, `merged`, `deployed`, `verified`, `blocked`; name each PASS/FAIL/BLOCKED/NOT RUN test and environment. Never equate code checks with live website, generated DWG with native grip behavior, or plausible art with official engineering guidance.
5. After two identical failed attempts with no changed evidence, stop that approach, record exact blocker and next action. No silent omissions, proprietary disclosure, tokens/secrets, forced pushes, destructive changes, fabricated geometry or bypassed source-integrity gates.
6. Multi-step work leaves a durable issue/PR receipt: user job, acceptance, base SHA, owned files, commit, checks and links, release state, risks and next exact step. Read it on resumption. Written instructions are not actual branch protections.

## Repository-specific controls

Public AutoLISP command toolkit: preserve APPLOAD behavior, command names, package/ZIP and attribution. Do not shadow T or rely on missing AutoLISP math/predicates; error paths and host state matter. Validate in AutoCAD when available, otherwise mark native verification NOT RUN.
