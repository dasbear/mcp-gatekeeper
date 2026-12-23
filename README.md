# MCP Gatekeeper

A small MCP server built security-first: least-privilege scoped tools, a human approval gate for state-changing calls, a hash-chained audit log, and a published trust model validated by a prompt-injection test pack.

**Status: Planned — lower priority, post-leave.** This repository currently contains
only the plan. No code has been written yet.

Part of Dylan Mednicoff's career-positioning portfolio for the goal
**"Find a less stressful job"** (remote Senior/Staff detection, AI/agent security,
threat intel, and product-security roles, post-parental-leave). The plan was built
from a Dec 2026 market scan of 42 security postings: each project exists to produce
a showable artifact for a specific, measured gap in what those postings ask for.

- Full spec: [PLAN.md](PLAN.md)
- Sibling projects: detection-as-code-lab, servitor-under-attack, mcp-gatekeeper,
  log-secrets-hunter, ai-triage-eval-bench, intel-to-detection-pipeline,
  agent-identity-census

Intended home: gitlab.dasbear.net (private). The GitLab projects could not be
created on 2026-12-23 — the `claude` glab account on devbox1 cannot create
projects in the `dasbear` personal namespace (API: 400 `namespace: is not valid`) —
so this repo was scaffolded locally with the same content and can be pushed
unchanged once the projects exist.
