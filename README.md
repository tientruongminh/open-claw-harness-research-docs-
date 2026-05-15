# OpenClaw & OpenHarness Research Vault

> Obsidian-style research notes dissecting two reference agent harness systems: **OpenClaw** (TypeScript multi-channel gateway daemon) and **OpenHarness** (Python CLI library). 185 notes across 13 chapters + appendix, including a buildable ~300 LOC Python blueprint to recreate a minimal harness from scratch.

---

## Quick start

1. Read [INDEX.md](./INDEX.md) for the full map
2. New to agent harnesses? -> [01-foundations/what-is-a-harness.md](./01-foundations/what-is-a-harness.md)
3. Want to build? -> [11-rebuild-blueprint/introduction-to-blueprint.md](./11-rebuild-blueprint/introduction-to-blueprint.md)

---

## Vault structure

```
01-foundations/         Vocabulary + mental model
02-overview/            One-pager per system + side-by-side
03-agent-loop/          The core loop -- one turn of response
04-tool-management/     Tools: registration, dispatch, governance
05-context-memory/      5 layers of memory + compaction + bootstrap
06-prompt-skills/       System prompt assembly + cache boundary + skills
07-models-providers/    Provider / Model / Runtime / Auth profile
08-multi-agent-sessions/ Multi-agent or single? Session lifecycle
09-gateway-channels/    Control plane (OpenClaw only)
10-governance-hooks/    Permission / approval / hook / audit
11-rebuild-blueprint/   Build minimal harness ~300 LOC -> production
12-adr/                 20 architectural decision records
13-anti-patterns/       20 must-avoid patterns
A-references/           Source pins, further reading, license
```

---

## Audience

Written for the curious engineer who wants to **rebuild** an agent harness (not just use one). Reading paths in [01-foundations/how-to-read-this-vault.md](./01-foundations/how-to-read-this-vault.md).

---

## Language

- **Narrative**: Vietnamese (with some English where natural)
- **Technical terms**: English
- **Code**: English / English-style comments

---

## License

- **Documentation**: CC-BY-4.0 (see [A-references/credits-and-license.md](./A-references/credits-and-license.md))
- **Code blueprints in chapter 11**: MIT

Cite freely, attribute back.

---

## Status

- Version 1.0 (complete) -- 2026-05-16
- 185 notes
- ~200K+ words
- Maintained as a living research vault

---

## Contributing

Issues and PRs welcome. Style guide in [01-foundations/conventions.md](./01-foundations/conventions.md). Spotted an error or outdated source pin? Open an issue.

---

## Not affiliated

This vault is independent research. Not officially associated with the OpenClaw or OpenHarness projects, Anthropic, OpenAI, or any vendor mentioned. All claims traceable to public source (see [A-references/source-pins.md](./A-references/source-pins.md)).
