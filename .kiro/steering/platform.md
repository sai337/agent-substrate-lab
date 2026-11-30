---
inclusion: always
---
# Part of the agent sandbox platform

This repo is one piece of the platform planned in sai337/agent-promotion-lab:
- Plan: agent-promotion-lab/docs/PLATFORM-PLAN.md (sbx to prod, identity, gateway, EKS security baseline, gates, battle tests).
- Tasks Kiro executes: agent-promotion-lab/.kiro/specs/agent-platform-e2e/tasks.md (this repo's steps are referenced there).
- Laptop steps: agent-promotion-lab/docs/LAPTOP-RUNBOOK.md.

Roles: Claude is architect and lead (designs and writes code); Kiro is the worker (deploys, runs, reports);
the owner approves spend, anything public, and promotions.
Report runs in agent-promotion-lab/docs/runs/ (one file per run, on a run/ branch, via PR). Never weaken a policy or
threshold to make a test pass; report the failure. Never paste secrets, account IDs or kubeconfigs into reports.
