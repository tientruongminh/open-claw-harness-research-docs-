# Extension Roadmap

> **TL;DR**
>
> 300 LOC blueprint = MVP. Extension path: 1K LOC (hooks + sub-agents + memory tools) -> 3K LOC (multi-provider + approval flow + audit) -> 10K LOC (plugin system + admin CLI + multi-tenant) -> 30K LOC (full OC-like gateway). Don't jump tiers. Add one feature, ship, iterate.

---

## 1. The growth curve

```
MVP (300 LOC)
   |  add hooks + sub-agents
   v
1K LOC (functional single-user)
   |  multi-provider, approval, audit
   v
3K LOC (mini production)
   |  plugins, admin CLI, multi-tenant
   v
10K LOC (small-to-mid SaaS)
   |  high availability, advanced features
   v
30K LOC (OpenClaw-level)
```

Each tier = useful product. Don't skip tiers.

---

## 2. Tier 1: 300 LOC -> 1K LOC

Features to add:

| Feature | Effort | Where it goes |
|---------|--------|---------------|
| Hook system (PRE/POST tool) | 1 day | New `hooks.py` ~80 LOC |
| Sub-agent spawn tool | 2 days | New `agents/` ~200 LOC |
| Slug memory notes | 1 day | Extend `memory.py` ~50 LOC |
| Skills list in prompt | 1 day | Extend `prompt.py` ~50 LOC |
| Cost tracking | 0.5 day | New `cost.py` ~40 LOC |
| OpenAI runtime (basic) | 2 days | New `openai_runtime.py` ~150 LOC |
| Better testing helpers | 1 day | `tests/conftest.py` |

Total: ~700 LOC, 1 week.

After: 1K LOC, multi-feature single-user harness.

---

## 3. Tier 2: 1K -> 3K LOC

Features:

| Feature | Effort | Where |
|---------|--------|-------|
| Multi-provider Runtime interface (proper) | 3 days | Refactor `runtime.py` |
| Failover chain | 2 days | New `failover.py` |
| Approval flow (async, channel-aware) | 5 days | New `approval/` ~300 LOC |
| Audit log (structured, redacted) | 3 days | New `audit.py` ~200 LOC |
| Metrics (Prometheus) | 2 days | New `metrics.py` |
| Tracing (OpenTelemetry) | 2 days | Integrate in engine |
| Bootstrap files (AGENTS, SOUL, TOOLS, etc.) | 2 days | Extend `prompt.py` |
| Snapshot tests for prompts | 1 day | `tests/snapshots/` |
| Permission policy fn (dynamic) | 2 days | Extend `permission.py` |
| Sandbox L2 (subprocess) | 3 days | New `sandbox/` |

Total: ~2K LOC, 4 weeks.

After: 3K LOC, mini production-grade.

---

## 4. Tier 3: 3K -> 10K LOC

Features:

| Feature | Effort | Where |
|---------|--------|-------|
| Plugin SDK (RPC) | 1 week | New `plugin/` ~500 LOC |
| Plugin process management | 1 week | `plugin/host.py` |
| Admin CLI | 1 week | New `admin/` ~400 LOC |
| Multi-tenant (Tenant model, scoping) | 2 weeks | Refactor throughout |
| Channel plugins (Telegram, Slack, Web) | 2 weeks | `channels/` ~600 LOC |
| Memory plugin slot (LanceDB, etc.) | 1 week | `memory/plugin.py` |
| Hot reload | 1 week | `plugin/lifecycle.py` |
| Audit -> external store (Elasticsearch) | 1 week | `audit/sinks/` |
| Cost roll-up per tenant + alerts | 3 days | `cost/aggregator.py` |
| Crash supervise + auto-respawn | 2 days | `plugin/host.py` |

Total: ~7K LOC, 3 months.

After: 10K LOC. Multi-channel multi-tenant production gateway.

---

## 5. Tier 4: 10K -> 30K LOC

This = OpenClaw-level. Features:

- HA (multiple gateway instances behind LB)
- Distributed session store (Redis cluster)
- Webhook ingest
- Advanced sandbox (Docker / firecracker)
- Conversational analytics
- A/B testing framework
- Vector memory consolidation (DREAMS pattern)
- Smart compaction with summarization quality metrics
- Sub-agent fleet management
- Multi-region deployment
- Compliance dashboards (SOC2, GDPR)
- Cost optimization tooling
- Auto-tuned prompt caching
- Failure injection / chaos testing

Each: weeks to months. Total: 6+ months.

---

## 6. When to jump tiers

| Tier | When |
|------|------|
| Stay at 300 LOC | Learning, prototyping, embedded |
| Move to 1K | Single-user CLI in production |
| Move to 3K | Small team / app, single tenant |
| Move to 10K | Multi-tenant SaaS, 10-100 users |
| Move to 30K | Public-facing, 1000+ users |

Premature scaling = waste.

---

## 7. Order of priority

If you must pick, ranked:

1. **Hooks for audit** -- before anything else
2. **`_messages` source of truth** -- foundation
3. **Sanitize + compaction** -- prevents API errors
4. **Permission stub** -- safety baseline
5. **Multi-provider Runtime interface** -- vendor lock-in safety
6. **Approval flow** -- for destructive ops
7. **Multi-tenant scoping** -- when 2nd customer
8. **Admin CLI** -- when ops team starts
9. **Plugin system** -- when ecosystem matters
10. **Hot reload** -- last, when scale demands

Don't reorder. Skip ahead only if forced.

---

## 8. What NOT to add prematurely

- **Plugin system** before 3 tenants
- **Failover** before 1 outage
- **Vector memory** before users complain about forgetting
- **Sub-agent fleet** before single-agent saturated
- **Docker sandbox** before security audit demands it

Each feature = maintenance + complexity. Add when need outweighs cost.

---

## 9. Cross-reference with chapters

Each tier maps to chapters:

| Tier | Chapters that cover |
|------|---------------------|
| 300 LOC | 3 (loop), 4 (tools), 5 (memory), 6 (prompt) |
| 1K | 4 (more tools), 6 (skills), 8 (sub-agent) |
| 3K | 7 (providers), 10 (governance, audit) |
| 10K | 9 (gateway), 10 (advanced), 11 (this) |
| 30K | All + ADRs |

Re-read chapters as you climb.

---

## 10. Final advice

The blueprint = a single starting point. Many architectures work. OC and OH = two of them. Yours = third.

What matters:

- Clear 7-wall separation
- Tool = code with schema
- `_messages` as source of truth
- Sanitize before API
- Cap tokens
- Audit material events
- Default deny
- Tool output = data

These = invariant truths. Implementation varies.

---

## 11. Building > reading

If you've read all 90+ notes, you know more than 99% of developers.

If you've built the 300 LOC blueprint, you know more than 99.9%.

The gap is 1 weekend of code.

Build it.

---

## 12. After the blueprint

Suggested next:

1. Read chapter 12 (ADRs) -- decision-making
2. Read chapter 13 (anti-patterns) -- bug avoidance
3. Build the blueprint
4. Try replacing 1 module with an OC/OH equivalent
5. Apply 1-2 patterns to Amoiq
6. Share what you learn

The vault = means to action. Action = the goal.

---

## 13. Related

- [introduction-to-blueprint](./introduction-to-blueprint.md)
- [minimal-loop-300-loc](./minimal-loop-300-loc.md)
- [amoiq-gateway-blueprint](./amoiq-gateway-blueprint.md)
- All chapters
