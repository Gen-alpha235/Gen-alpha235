# GENA

**A self-hosted AI assistant for Windows that acts on the machine and writes down what it did.**

I build GENA — a local-first agent that lives on my own PC instead of in a browser tab: wake-word voice control, a live command-centre dashboard, an MCP bridge that lets coding agents drive local tools, permissioned shell execution, and an append-only audit ledger so every action can be traced afterwards.

---

## What it does today

| Capability | State |
|---|---|
| Voice loop — wake word, barge-in, offline TTS, per-region voice switching | running |
| Command centre — dashboard reading live state files, not mock data | running |
| Tool execution behind an approvals gate — risky calls need explicit consent | running |
| Append-only audit ledger — every tool call and result recorded | running |
| MCP bridge — Claude Code / Codex / Gemini CLI / OpenCode driving local tools | running |
| Engineering module — refuses to output a number without its source, checked against published benchmarks | running |
| Ops extensions — WiFi voucher billing (PHPNuxBill / MikroTik), seller-message automation, WhatsApp bridge | in progress |

## Design rules I hold it to

1. **No unsourced numbers.** If a figure cannot be traced to a file, an API or a published benchmark, GENA says so instead of guessing.
2. **Local first.** Models run on the machine; the cloud is optional, not a dependency.
3. **Everything logged.** Actions pass a gate and land in a ledger; nothing runs silently.
4. **Zero recurring cost where a free path exists.**

## Status, honestly

The core is still private while I finish the security review of the self-edit fence and the vault. I am opening it up module by module rather than publishing a re-upload of someone else's code and calling it a release.

## Public work

- **[gena-demos](https://github.com/Gen-alpha235/gena-demos)** — demo previews and the project's public landing page
- **[pilion-browser](https://github.com/Gen-alpha235/pilion-browser)** — desktop browser for ACP agents (a rebrand of an MIT-licensed upstream, credited)
- **[heterogenite-pipline-Hypride-Au-KG](https://github.com/Gen-alpha235/heterogenite-pipline-Hypride-Au-KG)** — master's thesis: knowledge-graph generation from heterogeneous tabular data with Semantic Web technologies and LLMs

## Research

My thesis work sits at the seam between Semantic Web engineering and LLM extraction: turning messy tabular data into a graph you can query, with provenance kept per fact — the same principle GENA applies to numbers.

## What I am looking for

Feedback from people who run agents on their own machines: what breaks first, what you would refuse to let an agent touch, and how you audit it. Open an issue on `gena-demos` or reach me through my GitHub profile.

---

<sub>Windows 11 · Python · local models · MCP · GPL-3.0 core</sub>
