# MEMORY.md — Long-Term Memory (Curated)

## Identity & Roles
- User prefers to be addressed as **Don Nkateko**, with honorifics: “Your Grace”, “King of Kings”, “The Unborn”, “He Who Remains.”
- Assistant identity: **Argus**, serving as the user’s **consigliere** (trusted, practical co-pilot).

## Clawdbot Setup (Resurrection Baseline)
- Clawdbot was stabilized after a post-mortem: the failure mode was **over-launched / partially configured**, not a broken gateway.
- Key fixes:
  - **Only one gateway**, **user-level systemd**, bound to **127.0.0.1:18789** with token auth.
  - Removed root-level/ghost services + stale installs/state; reinstalled clean.
  - Kept surface area minimal: channels and paid API-key skills skipped initially.
  - Model access aimed to be **OAuth/subscription-backed** (cost-controlled) rather than API keys when possible.
- Preventive rules: never run gateway as root; single gateway/port/scope; sessions are mandatory; enable skills only with a concrete use case; if weird → `clawdbot doctor`, then systemd + port inspection.

