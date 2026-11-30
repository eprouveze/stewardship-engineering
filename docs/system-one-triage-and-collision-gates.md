# System-1 Triage vs. Deterministic Verification (and Merge-Time Collision Gates)

*Architectural field note for [Stewardship Engineering](https://stewardshipengineering.com) — derived from production unattended-fleet telemetry (22,111 System-1 decision calls logged Sept–Nov 2026) and Workday's "Autocomplete for Actions" pattern.*

---

## 1. The Cost-Tiered Loop Has Two Halves

Stewardship Engineering's **Cost-Tiered Loop** runs cheap deterministic gates on every cycle before waking a frontier model. But many real-world routing and pre-filtering decisions are *semantic*, not regex-expressible:

- Should a shell command pause for human confirmation?
- Which of 14 diagram layouts or 5 customer cards does a partially-typed prompt map to?
- Which 10 of 200 catalog items match a natural-language query without standing up a vector database?

Running a frontier System-2 LLM inside those tight loops costs seconds of latency and dollars per thousand turns. Running a **System-1 decision model** (typed `noul` probabilities, `choice` routing, or `score` ranking — e.g. TypeSafe Jev, Qwen rerankers, or local classifiers) drops those checks to ~200–350 ms and pennies per thousand calls.

---

## 2. The One-Second Boundary: Where System-1 Fails

Production telemetry across **22,111 live calls** (`13.73M` input tokens, `1.89M` output tokens, `487` fail-neutral fallbacks) revealed a sharp empirical boundary we call **the One-Second Boundary**:

| Task Shape | Example | System-1 Verdict | Why |
|---|---|---|---|
| **Atomic intent routing** | Choosing among 5–14 discrete action cards (`"just chat"` fallback) | **Works** | Bounded choice set; immediately obvious in <1 second |
| **Atomic risk triage** | Shadow Bash gate (`18,173` calls, `0.23–0.34s` p50) | **Works** | Asks concrete atomic questions (`credential_exposure`, `irreversible_loss`) |
| **Bounded semantic filtering** | Scanning `<= 200` catalog rows in parallel instead of a vector DB | **Works** | Per-row `noul` probability + hard deadline + local fallback |
| **Nuanced evidence verification** | *"Does this terse CLI output prove the claim in the ledger?"* | **Fails** | Short outputs (`9`, `OPEN`, branch ref) score falsely low against rich prose |

**Stewardship Rule — Separate System-1 Triage from Dumb Settlement:**
1. **System-1 models may route, pre-filter, and raise advisory flags — never settle the outcome ledger.**
2. **Outcome settlement stays strictly on deliberately dumb deterministic verifiers** (exit codes, SQL/API state assertions, or explicit human review verdicts).
3. **Every System-1 adapter must fail neutral** (`timeout`, `5xx`, or unset key returns `NO_OPINION` and falls back to the deterministic baseline).
4. **Taint boundaries still hold:** System-1 endpoints are third-party inference calls unless self-hosted. Never send `auth_secrets`, private memory stores, or non-cleared customer PII.

---

## 3. Merge-Time Capability Collision Gates (Rung-6 Hygiene)

At **Rung 6**, agents and operators continuously add new skills, tool wrappers, routes, and UI action cards. Adding a 15th card or 147th skill can silently hijack triggers that belonged to an existing one — a failure mode invisible to single-unit tests.

**Stewardship Rule — Gate Merges on Pairwise Collision Evals:**
- **Skills / Agent Triggers:** Before merging a new or edited skill, run a pairwise trigger-overlap eval comparing the proposed skill (both frontmatter `name` and quoted/tokenized trigger phrases) against the entire existing catalog. Catch duplicate names and overlapping trigger phrases at PR time, not in production routing.
- **UI Action Cards / Routers:** Maintain a fixed, labeled multi-class eval set covering every card plus the escape hatch (`"freeform"` / `"question libre"` / `"just chat"`), failing CI if overall accuracy drops or any card pair exceeds a collision ceiling.

---

## Summary of Additions to the Stewardship Stack

- **`heartbeat` (`docs/design.md`):** Recommends a merge-time skill-collision check whenever an adopted fleet installs multiple skills.
- **`rightmodel` (`docs/plans/2026-11-30-system-one-decision-lane.md`):** Specifies typed `system1` routing classes (`binary_noul`, `bounded_choice`, `semantic_score`) gated by the `taint → availability → capability → cost` cascade.
