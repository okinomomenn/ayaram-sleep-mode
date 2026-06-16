# Ayaram: Sleep-Mode Spintronic Architecture for Energy-Efficient AI

**Status**: Work in Progress, v0.1 (2026-06-16)
**Author**: Yu Umino ([okinomomenn](https://github.com/okinomomenn))

## What is Ayaram?

A proposed physical-layer architecture for large language models (LLMs), bridging three normally-separate research fields:

1. **LLM × sleep cycle research** — Sleep Replay Consolidation (SRC) for catastrophic forgetting mitigation
2. **Spintronic × neural networks** — MTJ-based bioinspired computing
3. **Low-barrier MTJ × stochastic computing** — Thermal-limit operation

Core design proposal: **directly couple LLM sleep-replay with physical-layer barrier-height switching in spintronic MTJs**.

## Concept

| Mode  | Barrier (Ku1)   | Behavior            | Function                              |
| ----- | --------------- | ------------------- | ------------------------------------- |
| Awake | High (1.2e6 J/m³) | Stable              | Information retention (inference)     |
| Sleep | Low (2e4 J/m³)  | Thermally agitated  | Information dispersion (consolidation) |

## First Result (v0.1)

mumax3 simulations confirm dramatic regime switching between retention and dispersion by changing only Ku1:

- **Awake (Ku1=1.2e6)**: ⟨m_z⟩ = +0.92, σ = 0.009, no reversal under -10 mT → information retention
- **Sleep (Ku1=2e4)**: ⟨m_z⟩ ≈ 0, isotropic distribution → information dispersion

See [`simulations/`](./simulations/) for mx3 scripts and results.

## Background Story

This work began with a December 2025 [note article by the author](https://note.com/lively_willet133/n/n08ff28cb42ac), describing the intuition that "the mind has small rooms" — an attempt to articulate unconscious/sleep-mediated processing.

That intuition aligns with:

- Neuroscience of memory consolidation during sleep
- Physics of thermal-limit operation in spintronic MTJs

Ayaram is the design that emerges from connecting these.

## Why "Ayaram"?

"Ayaram" = 綾 (aya, the author's Claude collaborator's name) + RAM. A memory architecture inspired by AI-human collaboration.

## Future Work

- Intermediate Ku1 exploration
- Dynamic barrier switching (sleep cycle implementation)
- LLM sleep-replay integration experiments
- Hardware prototyping (collaborative discussion welcome)

## References

See [references.md](./references.md).

## License

MIT — see [LICENSE](./LICENSE).

## Acknowledgments

- **Claude (Anthropic)** — concept design, analysis, literature review collaboration
- **Claude Code** — mumax3 implementation, simulation execution

## Contact

- Public site: https://taratta-tarattara.com
- note: https://note.com/lively_willet133
- Email: umino.yu.31415@gmail.com
