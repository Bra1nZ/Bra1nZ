<div align="center">

# Bra1nZ

**MCP tooling for real computers.** Android phones, KDE desktops, and the evidence that keeps the claims honest.

[![MCP](https://img.shields.io/badge/MCP-servers-6f42c1?style=flat-square)](https://github.com/Bra1nZ?tab=repositories&q=mcp)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Rust](https://img.shields.io/badge/Rust-Craft%20apps-000000?style=flat-square&logo=rust&logoColor=white)](https://github.com/Bra1nZ?tab=repositories&q=craft)

</div>

---

## What I build

**[android-use-mcp](https://github.com/Bra1nZ/android-use-mcp)** — an MCP server that gives an agent hands on a physical Android phone. It observes the accessibility tree, taps by stable refs, and reconnects to wireless ADB by itself. No screenshots in the model context, no runtime dependencies.

**[screenshot-mcp](https://github.com/Bra1nZ/screenshot-mcp)** — the same idea for the desktop: an agent drives a real Konsole window on KDE Plasma 6 / Wayland and captures the result with Spectacle.

**[dev-sec-skills](https://github.com/Bra1nZ/dev-sec-skills)** and **[negative-test-first](https://github.com/Bra1nZ/negative-test-first)** — agent skills for the part most demos skip: proving that a security, correctness, or data claim actually holds.

## How I work

- **The interface beats the pixel.** A semantic tree is cheaper, deterministic, and debuggable. Screenshots are for humans, not for text-only models.
- **A claim is a test.** A rule is covered when violating it fails. Everything else is a guess with good formatting.
- **Local by default.** Stdio, your machine, your device. The least surprising integration wins.

## Featured

| Repository | What it is |
| --- | --- |
| [android-use-mcp](https://github.com/Bra1nZ/android-use-mcp) | Text-first Android computer-use over ADB, MCP native. |
| [screenshot-mcp](https://github.com/Bra1nZ/screenshot-mcp) | KDE Plasma 6 / Wayland console control and screenshots for agents. |
| [dev-sec-skills](https://github.com/Bra1nZ/dev-sec-skills) | Security skills: negative testing, documentation claims, invariants. |
| [negative-test-first](https://github.com/Bra1nZ/negative-test-first) | Testing discipline as an agent skill. |
| [Converter](https://github.com/Bra1nZ/Converter) | Batch `.docx` to `.pdf` conversion in Python. |

<details>
<summary>Also around</summary>

Forks and experiments around the [Craft apps](https://github.com/Bra1nZ?tab=repositories&q=craft): clean-room Rust reimplementations of mail, documents, decks, grids, and PDF tooling.

</details>

<div align="center">
<sub>Open an issue or a discussion in any repository. English or Russian.</sub>
</div>
