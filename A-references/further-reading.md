# Further Reading

> **TL;DR**
>
> Curated list of external resources for going deeper. Organized by topic: agent architectures, LLM providers, prompt engineering, memory systems, security, observability. Plus essential papers and influential blog posts. Use as study path after the vault.

---

## 1. Agent architectures

### Books

- **"Building LLM Apps in Production"** by various (O'Reilly). Production patterns.
- **"Designing Data-Intensive Applications"** by Martin Kleppmann. Foundational for stateful systems including agents.

### Blog posts

- Anthropic Engineering Blog -- "Building Effective Agents" (2024)
  - https://www.anthropic.com/research/building-effective-agents
  - Multi-agent vs single-agent patterns
- OpenAI Blog -- "Practices for Governing Agentic AI Systems"
  - Policy frameworks
- Lillian Weng -- "LLM Powered Autonomous Agents"
  - https://lilianweng.github.io/posts/2023-06-23-agent/
  - Foundational primer

### Codebases (worth reading)

- **OpenHarness** (this vault primary)
- **OpenClaw** (this vault primary)
- **AutoGen** (Microsoft): multi-agent framework
- **LangGraph** (LangChain): graph-based agent runtime (Amoiq uses)
- **Smolagents** (Hugging Face): minimal agent loop
- **Goose** (Block): agent + sandbox

---

## 2. LLM providers

### Anthropic

- Anthropic API docs: https://docs.anthropic.com
- Tool use guide: https://docs.anthropic.com/en/docs/build-with-claude/tool-use
- Prompt caching: https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching
- Streaming: https://docs.anthropic.com/en/api/messages-streaming

### OpenAI

- Function calling: https://platform.openai.com/docs/guides/function-calling
- Structured outputs: https://platform.openai.com/docs/guides/structured-outputs
- Realtime API: https://platform.openai.com/docs/guides/realtime

### Provider patterns

- **"LLM Provider Failover"** posts (search: AWS Bedrock multi-provider)
- **OpenRouter** (LLM aggregator): https://openrouter.ai/docs

---

## 3. Prompt engineering

### Books

- **"Prompt Engineering for Generative AI"** by James Phoenix, Mike Taylor (O'Reilly)
- **"AI Engineering"** by Chip Huyen (O'Reilly, 2024-2025)

### Papers

- **"Chain-of-Thought Prompting"** -- Wei et al. (2022)
- **"ReAct: Reasoning + Acting"** -- Yao et al. (2022) -- foundational for tool-using agents
- **"Reflexion: Verbal RL"** -- Shinn et al. (2023)
- **"Constitutional AI"** -- Bai et al. (Anthropic, 2022)

### Blog

- **Anthropic's Prompt Library**: https://docs.anthropic.com/en/prompt-library
- **dair-ai/Prompt-Engineering-Guide**: https://github.com/dair-ai/Prompt-Engineering-Guide

---

## 4. Memory & context

### Papers

- **"MemGPT"** -- Packer et al. (2023) -- memory hierarchy for LLMs
- **"Retrieval-Augmented Generation"** -- Lewis et al. (2020) -- RAG foundation
- **"LongRoPE"** -- Microsoft -- extending context to 2M+ tokens

### Tools

- **LanceDB**: vector DB (used as OC memory plugin)
- **Qdrant**: vector DB
- **Pinecone**: managed vector DB
- **Weaviate**: vector DB + graph

### Blog

- LangChain "Memory" docs
- Pinecone "Long-term memory for agents"

---

## 5. Security & governance

### Prompt injection

- **"Prompt Injection Attacks Against GPT-3"** -- Perez & Ribeiro (2022)
- **"Universal Adversarial Triggers"** -- Wallace et al. (2019)
- **NIST AI Risk Management Framework**: https://www.nist.gov/itl/ai-risk-management-framework
- **OWASP Top 10 for LLM Apps**: https://owasp.org/www-project-top-10-for-large-language-model-applications/

### Sandboxing

- **Firecracker** (AWS Lambda's microVM): https://firecracker-microvm.github.io/
- **gVisor** (Google's userspace kernel): https://gvisor.dev/
- **Linux seccomp** docs

### Secrets management

- **HashiCorp Vault**: https://www.vaultproject.io/docs
- **AWS Secrets Manager**: docs
- **GitLeaks** (pre-commit secret scanner): https://github.com/gitleaks/gitleaks

---

## 6. Observability

### Metrics

- **Prometheus**: https://prometheus.io/docs/
- **OpenTelemetry**: https://opentelemetry.io/docs/

### Logging

- **Vector** (log shipper): https://vector.dev/
- **Loki** (log aggregation): https://grafana.com/docs/loki/

### Tracing

- **Jaeger**: https://www.jaegertracing.io/docs/
- **Tempo**: https://grafana.com/docs/tempo/

### LLM-specific observability

- **Langfuse**: https://langfuse.com/ -- LLM observability
- **Helicone**: https://helicone.ai/ -- LLM proxy + logging
- **LangSmith** (LangChain): trace + eval

---

## 7. Multi-tenant SaaS architecture

### Books

- **"Designing Cloud Data Platforms"** -- Saxena, Gupta
- **"Building Multi-Tenant SaaS"** (AWS whitepaper)

### Patterns

- **Tenant isolation levels** (silo, pool, bridge)
- **Per-tenant encryption**
- **Compliance-driven design** (HIPAA / PCI-DSS / SOC2)

---

## 8. Streaming

### SSE (Server-Sent Events)

- MDN: https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events
- Anthropic streaming spec
- WebSocket as alternative

### Async iteration

- Python `asyncio` async generators docs
- TypeScript / JS `AsyncIterable` MDN

---

## 9. Testing LLM apps

### Tools

- **pytest-snapshot**: for prompt snapshot tests
- **promptfoo**: prompt evaluation framework: https://promptfoo.dev/
- **DeepEval**: LLM evaluation: https://docs.confident-ai.com/

### Patterns

- Property-based testing with hypothesis
- LLM-as-judge for response quality
- Golden output regression tests

---

## 10. Books / courses to deepen

- **"Designing Data-Intensive Applications"** (Kleppmann) -- foundations
- **"Site Reliability Engineering"** (Google) -- production discipline
- **"Software Engineering at Google"** -- patterns
- **Hugging Face NLP Course** -- transformer fundamentals
- **fast.ai NLP** -- practical

---

## 11. Communities

- **r/LocalLLaMA** -- open-source LLM news
- **r/MachineLearning** -- research
- **Anthropic Developer Discord**
- **OpenAI Developer Forum**
- **LangChain Discord**

---

## 12. After this vault, next steps

1. Read the OH source -- 1 weekend, ~3K LOC
2. Skim OC source -- 1 day, find your area of interest
3. Build the 300 LOC blueprint -- 1 weekend (or 1 week with extensions)
4. Pick 1 ADR from chapter 12, apply to Amoiq
5. Pick 1 anti-pattern from chapter 13, audit Amoiq for it
6. Contribute back: write a note about something missing here

The point of reading: act.

---

## 13. Related

- [INDEX](../INDEX.md)
- [source-pins](./source-pins.md)
- [chapter 11 introduction-to-blueprint](../11-rebuild-blueprint/introduction-to-blueprint.md)
