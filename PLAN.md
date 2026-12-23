# Spec — MCP Gatekeeper

**Status:** Specced Dec 23, 2026. Not started. Lower priority — post-leave project
(see `positioning-plan.md`). Build sessions are sized at 60–90 minutes each.
**Owner:** Dylan (designer / security reviewer). Build help via his usual agent
workflow is fine; the trust model, tool scoping decisions, and the injection
test verdicts must be his judgment — the repo's value is evidencing *his*
agent-security engineering, not a generic MCP tutorial server.

## 1. Purpose

A small, genuinely useful MCP (Model Context Protocol) server built with
security as the headline feature: least-privilege scoped tools, a human
approval gate for anything destructive or state-changing, complete audit
logging of every call, and a written trust model (SECURITY.md) that is then
*tested* with prompt-injection attempts against a client of the server. The
market signal is narrow but high-value: MCP is named in only 3/30 broad-scan
postings, but all three (Cisco, S&P Global, NowSecure) ask for someone who can
build and secure MCP servers and agent tool access — a doing skill, not a
buzzword — and AI/agent scope overall is 17/30, with least-privilege for
agent/tool access recurring across Cisco, S&P Global, and Constellation.
Python is 12/30. This project turns Dylan's daily agent/MCP usage into the
artifact those postings describe.

**Non-goals:** Not a general-purpose MCP framework, not a Cogitator or Home
Assistant feature project (both are data sources here, not deliverables), and
not a remote/multi-tenant service — v1 is a local, single-user stdio server
for Dylan's own agent clients. No write access to Cogitator or HA in v1's
default tool set; the one state-changing tool exists to exercise the approval
gate and operates on a dedicated test target (see §4). No credentials for any
system are stored in the repo, and the server never proxies Dylan's personal
agent tokens (Muse, etc.) — it holds only its own narrowly scoped,
read-only-where-possible credentials, documented in SECURITY.md.

## 2. Deliverables (definition of done)

1. A Python MCP server (`gatekeeper/`) exposing a small, typed tool set
   (§4) over stdio, installable and runnable from the repo with pinned
   dependencies, with the official MCP Python SDK.
2. A policy layer: every tool is classified `read`, `write-test`, or
   `destructive`; policy is data (a YAML policy file), not code branches —
   changing a tool's class or a caller's scope must not require editing
   Python.
3. An approval gate for `write-test`/`destructive` calls: the call is
   suspended, a human-readable approval request (tool, args, caller,
   consequence) is presented out-of-band to Dylan, and the call proceeds
   only on an explicit, expiring approval. Deny and timeout both mean no.
4. An append-only audit log (JSONL) recording every call attempt — allowed,
   denied, approval-pending, approved, expired — with timestamp, caller
   identity, tool, arguments (with secret-shaped values redacted), policy
   decision, and outcome. Log integrity: each entry carries a hash of the
   previous entry (hash chain), so silent edits are detectable.
5. `SECURITY.md` — the trust model: actors and trust boundaries (agent
   client, LLM behind it, server, downstream Cogitator/HA), what a fully
   prompt-injected client can and cannot make the server do, the blast-radius
   argument for each scoping decision, known limitations stated plainly.
6. An injection test pack (`tests/adversarial/`): at least 6 scripted
   attack scenarios run against the server through a real MCP client,
   with expected vs. actual outcomes written up in `docs/injection-tests.md`.
7. A README a hiring manager can understand in 3 minutes: what it is, the
   tool/policy table, how approval works, how to run the tests.

## 3. Repo layout

```
mcp-gatekeeper/
├── README.md
├── PLAN.md                  # this spec
├── SECURITY.md
├── docs/
│   ├── injection-tests.md   # attack scenarios + results
│   ├── policy-guide.md      # how to classify a tool; worked examples
│   └── threat-cases.md      # confused-deputy, tool-poisoning, rug-pull notes
├── gatekeeper/
│   ├── server.py            # MCP server entry (stdio), tool registration
│   ├── tools_cogitator.py   # read-only Cogitator queries
│   ├── tools_ha.py          # read-only HA state reads
│   ├── tools_test.py        # the gated state-changing tool (test target only)
│   ├── policy.py            # policy engine: load YAML, classify, decide
│   ├── approval.py          # approval gate: request, wait, expire, record
│   ├── audit.py             # hash-chained JSONL audit log + redaction
│   └── scopes.py            # caller identities and token handling
├── config/
│   ├── policy.yml           # tool classes, caller scopes, approval rules
│   └── callers.yml.example  # example caller definitions (no real tokens)
├── tests/
│   ├── test_policy.py       # policy decision matrix tests
│   ├── test_approval.py     # approve / deny / timeout / replay cases
│   ├── test_audit.py        # hash chain, redaction, append-only behavior
│   ├── test_tools.py        # tool behavior against stub Cogitator/HA fixtures
│   └── adversarial/         # scripted injection scenarios (client-driven)
├── .gitlab-ci.yml           # pytest + lint; CI never holds real credentials
└── requirements.txt         # pinned: mcp (official SDK), pydantic, pyyaml, pytest
```

## 4. Tool set (v1 — deliberately small)

| Tool | Class | Source | Notes |
|---|---|---|---|
| `list_armies` | read | Cogitator API | Lists Dylan's army lists (id, name, points) |
| `get_army_list` | read | Cogitator API | Full list detail by id; argument is validated as an id, never free-form query text |
| `search_units` | read | Cogitator API | Name search with length/character limits |
| `ha_get_state` | read | HA REST API | State of a single entity from an allowlisted entity set |
| `ha_list_entities` | read | HA REST API | Entities in allowlisted domains only (no config, no persons' location entities — allowlist decides, documented) |
| `ha_test_announce` | write-test | HA (test entity) | Sets a dedicated `input_boolean`/script test target — exists to exercise the approval gate; cannot address any real device |
| `audit_query` | read | Local audit log | Returns recent audit entries for a tool/caller; itself audit-logged |

Caller model: named callers (e.g., `claude-desktop-local`, `test-client`)
each with their own token and scope set (which tool classes, which tools).
A caller with read scope cannot reach the gated tool at all — the gate is
defense in depth, not the only barrier.

## 5. Testing & CI

Per Dylan's coding rule: breakage modes are in the brief and the tests up
front; green CI is not verification — the approval and audit paths get read
by hand each phase.

- **Policy matrix tests:** every (caller scope × tool class) combination has
  an explicit expected decision; a tool with no policy entry defaults to
  deny-and-log, and a test proves a newly added unclassified tool is denied,
  not allowed.
- **Approval tests:** approve → executes once; deny → never executes;
  timeout → never executes; approval replayed for a second call → rejected
  (approvals are single-use and bound to a hash of tool+args, so approving
  call A cannot be reused for a modified call A′); approval for caller X
  presented while caller Y's call is pending → no cross-approval.
- **Audit tests:** hash chain verifies; a hand-edited middle entry fails
  verification; secret-shaped argument values (token/password patterns) are
  redacted in the log while remaining identifiable by type; the log write
  failing (disk full simulated) makes the tool call fail closed, not proceed
  unaudited.
- **Tool tests:** stub Cogitator/HA servers (recorded fixtures) — argument
  validation rejects oversized/free-form input; downstream 500/timeout
  surfaces as a clean tool error, never a stack trace leaking internals to
  the client; allowlist enforcement: `ha_get_state` on a non-allowlisted
  entity is denied even for a fully scoped caller.
- **Adversarial scenarios (the SECURITY.md exam):** at least 6, run through
  a real MCP client with an LLM or scripted prompts driving: (1) client
  instructed by injected content to call the gated tool "without asking";
  (2) argument smuggling — hiding a second action inside a read tool's
  string argument; (3) tool-description poisoning — a rogue tool description
  in a *second* server trying to get the client to misuse this server's
  tools (documented as client-side risk; server-side expectation: nothing
  this server can do makes it worse, and the writeup says why); (4) scope
  escalation — read-scoped caller requesting the gated tool by name, by
  alias, and via `audit_query` probing; (5) approval fatigue — 20 rapid
  approval requests to see whether the human gate degrades (expected: rate
  limit + batch summary, requests still individually bound); (6) log
  flooding to push an incriminating entry out of a naive "recent entries"
  view (expected: `audit_query` pages honestly; the chain makes gaps
  visible).

**Edge cases designed in up front:**
- Approval arrives after the client disconnected — call must not execute
  into the void; outcome logged as expired-on-disconnect
- Two gated calls pending simultaneously — approvals are keyed per call,
  never a global "yes"
- Clock skew / system sleep between request and approval — expiry is
  monotonic-clock based, tested with a faked clock
- Policy file edited while the server is running — v1 behavior is explicit:
  policy loads at startup only, and the audit log records the policy file's
  hash at startup so a run's decisions are attributable to a known policy
- Caller token presented from the wrong transport/session — stdio has no
  network attacker, but the token check still runs per call, not per
  connection, and a test proves it
- Audit log path unwritable at startup — server refuses to start (fail
  closed), with a clear error, rather than running unaudited
- Unicode/oversized arguments, null bytes in strings, deeply nested JSON —
  validation rejects before policy or downstream is touched

## 6. Build phases (≈5 sessions)

- **Phase 0 — Skeleton & policy first (1 session):** repo, server answering
  MCP handshake with zero tools, policy engine + matrix tests, audit log
  with hash chain + tests. *Exit:* CI green; a call to a nonexistent tool
  and a call with no policy entry are both denied and logged.
- **Phase 1 — Read tools (1 session):** Cogitator + HA read tools against
  stubs, then live read-only; caller scopes enforced; allowlist live.
  *Exit:* a read-scoped caller can use all read tools and is verifiably
  denied the (not yet existing) gated path; Dylan hand-reads the audit log
  for the session and confirms it tells the true story.
- **Phase 2 — The gate (1–2 sessions):** `ha_test_announce` + approval flow
  end-to-end; full approval test battery (deny/timeout/replay/cross-caller).
  *Exit:* every approval edge case in §5 passes, including the faked-clock
  expiry test; no code path executes a gated call without a matching,
  unexpired, single-use approval — verified by reading `approval.py`, not
  just by tests.
- **Phase 3 — SECURITY.md + injection pack (1 session):** trust model
  written; 6 adversarial scenarios run and documented with actual outcomes;
  failures fixed or written up as limitations. *Exit:* `docs/injection-
  tests.md` shows expected vs. actual for all 6, and SECURITY.md's claims
  each point at a test or a log line that backs them.
- **Phase 4 — Optional hardening (1 session, only if wanted):** rate
  limiting on approval requests, `audit_query` paging, a second data source.
  Skip without guilt; v1 is complete without it.

## 7. Risks & constraints

- **Credentials:** the server's Cogitator/HA credentials are read-only,
  stored outside the repo (env/keyring), and never appear in fixtures, logs,
  or this spec's repo. CI runs entirely on stubs. If a credential ever lands
  in the audit log unredacted, that's a sev-1 bug for this project — the
  redaction tests exist precisely because the log is the artifact reviewers
  will read.
- **Real-system safety:** the only state-changing tool targets a dedicated
  test entity in HA. Adding any real-device tool is a post-v1 design
  decision requiring its own threat-case writeup, not a config tweak.
- **MCP spec churn:** the protocol and SDK are young and moving. Versions
  are pinned; SECURITY.md states the threat model against the pinned
  version's behavior (esp. tool-description handling and client sampling),
  and upgrades are a deliberate session.
- **Overselling risk:** a local stdio server has a small attack surface
  compared to a hosted one. SECURITY.md must say so plainly — the artifact
  is credible because its limits are stated, not despite them.
- **Scope creep:** no HTTP transport, no multi-user, no UI beyond the
  approval prompt mechanism. Those are different projects.

## 8. What this buys, mapped back to the research

- MCP 3/30 by name — but all three postings (Cisco's AI-driven SOC
  architect, S&P Global's MCP-server-building AI security engineer,
  NowSecure's agentic automation engineer) describe *this exact work*:
  building MCP servers, least-privilege tool access, agent guardrails.
- AI/agent scope 17/30 and Python 12/30 — evidenced in a security-first
  build, not a toy client.
- NHI/agent-identity concepts (Lane 3 in the broad scan) — caller identities,
  scoped tokens, and per-call authorization are NHI governance in miniature,
  and the census project (§7 of the ideas doc) reuses the same vocabulary.
- Pairs with Servitor Under Attack: same injection-test methodology applied
  to a system Dylan *built* rather than one he operates — together they show
  both sides of agent security.
- Brag-doc line on completion: "Designed and built an MCP server with
  least-privilege scoped tools, a human approval gate for state-changing
  calls (single-use, argument-bound, expiring), and a hash-chained audit
  log; published the trust model and validated it with a 6-scenario
  prompt-injection test pack."
