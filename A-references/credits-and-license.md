# Credits & License

> **TL;DR**
>
> This vault is original research synthesis. Inspired by OpenClaw and OpenHarness source code. Code blueprints in chapter 11 are MIT-licensed conceptual demonstrations. Documentation = CC-BY-4.0. Cite freely. If something's wrong, raise an issue.

---

## 1. Credits

### Source inspirations

- **OpenClaw**: production-grade multi-tenant agent gateway. Inspiration for chapters 7, 9, 10 (gateway / governance).
- **OpenHarness**: minimal Python CLI agent harness. Inspiration for chapters 3, 4, 5, 11 (loop / tools / memory / blueprint).
- **Anthropic Claude SDK + docs**: streaming protocol, tool use, prompt caching.
- **OpenAI Function Calling docs**: provider abstraction patterns.
- **LangGraph / LangChain**: state graph patterns (Amoiq context).
- **Anthropic "Building Effective Agents"** blog post: multi-agent vs single-agent framing.

### Concept origins

Several concepts in this vault are common patterns from the broader agentic AI ecosystem:

- **ReAct loop** -- Yao et al. (2022)
- **Reflexion** -- Shinn et al. (2023)
- **MemGPT** -- Packer et al. (2023)
- **Constitutional AI** -- Bai et al. (Anthropic, 2022)
- **RAG** -- Lewis et al. (2020)

We synthesize, structure, and apply to two specific implementations. Original synthesis = this vault.

---

## 2. Vault license

### Documentation (this vault)

**Creative Commons Attribution 4.0 International (CC-BY-4.0)**

You can:

- Share -- copy and redistribute
- Adapt -- remix, transform, build upon
- Use commercially

Attribution required: link back to source or cite "open-claw-harness-research-docs."

Full text: https://creativecommons.org/licenses/by/4.0/

### Code blueprints (chapter 11)

**MIT License**

Conceptual code in chapter 11 is for learning and adaptation. Use freely:

```
Copyright (c) 2026 [vault author]

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be included
in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
```

---

## 3. Trademark notices

- "OpenClaw" and "OpenHarness" are not affiliated with this vault. We document them from publicly observable behavior + documentation.
- "Claude" is a trademark of Anthropic PBC.
- "GPT-4", "ChatGPT" are trademarks of OpenAI.
- "Cursor", "Slack", "Telegram", "Discord" are trademarks of their respective owners.

No endorsement implied.

---

## 4. Disclaimer

This vault is:

- **Research notes** -- best-effort accuracy at time of writing
- **Not official documentation** for OC or OH
- **Not production-ready code** in chapter 11 -- conceptual demonstration
- **Not security advice** -- engage security professional for production

If you ship a harness based on this vault, you own the result. Test, audit, harden.

---

## 5. Contributing

If you find:

- Errors / outdated info
- Missing topic
- Better example
- Pattern from your experience

Open an issue or PR. Vault improves with community input.

### Style guide

- Vietnamese narrative, English technical terms
- Code blocks: ASCII-friendly characters
- Source pins where applicable
- Cross-link generously
- Each note: 100-400 lines

### What NOT to contribute

- Vendor marketing
- Proprietary internal details (your company's secrets)
- Untested claims

---

## 6. Acknowledgments

This vault would not exist without:

- The OpenClaw + OpenHarness authors and their public documentation
- Anthropic's technical blog and API docs
- The broader open-source agentic AI community
- Vietnamese tech community (terminology, idioms)
- The user who commissioned this research and read every note

Thank you.

---

## 7. Contact

Issues, PRs, questions: GitHub repository (link in INDEX).

For commercial consulting based on this vault: contact via repo.

---

## 8. Citing this vault

```
@misc{openclaw-openharness-research,
  title = {OpenClaw \& OpenHarness: An Agentic Harness Research Vault},
  author = {[author]},
  year = {2026},
  howpublished = {\url{https://github.com/.../open-claw-harness-research-docs-}},
  note = {Vietnamese narrative, English technical terms; CC-BY-4.0}
}
```

---

## 9. Version

- Version: 1.0 (initial complete release)
- Date: 2026-05-16
- Approximate notes: 110+
- Approximate words: 200K+

Subsequent versions: see CHANGELOG.

---

## 10. Related

- [INDEX](../INDEX.md)
- [source-pins](./source-pins.md)
- [further-reading](./further-reading.md)
