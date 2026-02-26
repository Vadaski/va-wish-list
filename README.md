# VA Wish List

> **10 world-class projects, wished into existence by a single sentence each.**
>
> The official showcase for the VA stack: [va-wish-engine](https://github.com/nicepkg/va-wish-engine) + [va-auto-pilot](https://github.com/nicepkg/auto-pilot)

## Live Demos

Every project is deployed and playable right now:

| # | Project | Live Demo | Source | What It Is |
|---|---------|-----------|--------|------------|
| 001 | **VA Mission Control** | [Launch](https://vadaski.github.io/va-mission-control/) | [GitHub](https://github.com/Vadaski/va-mission-control) | NASA-style real-time dashboard visualizing the VA wish-engine pipeline |
| 002 | **Chronoscape** | [Launch](https://vadaski.github.io/chronoscape/) | [GitHub](https://github.com/Vadaski/chronoscape) | Interactive 3D Git history explorer — every commit is a star |
| 003 | **SonicType** | [Launch](https://vadaski.github.io/sonic-type/) | [GitHub](https://github.com/Vadaski/sonic-type) | Typing speed test meets rhythm game with audio feedback & combos |
| 004 | **DataSculpt** | [Launch](https://vadaski.github.io/data-sculpt/) | [GitHub](https://github.com/Vadaski/data-sculpt) | Zero-config data visualization — drop any CSV, get instant charts |
| 005 | **Regex Realm** | [Launch](https://vadaski.github.io/regex-realm/) | [GitHub](https://github.com/Vadaski/regex-realm) | 30+ levels of gamified regex learning with real-time visualization |
| 006 | **Code Cinema** | [Launch](https://vadaski.github.io/code-cinema/) | [GitHub](https://github.com/Vadaski/code-cinema) | 20+ algorithm visualizations with step-through animation |
| 007 | **Pixel Forge** | [Launch](https://vadaski.github.io/pixel-forge/) | [GitHub](https://github.com/Vadaski/pixel-forge) | Professional pixel art editor with layers, animation & GIF export |
| 008 | **TerraGen** | [Launch](https://vadaski.github.io/terra-gen/) | [GitHub](https://github.com/Vadaski/terra-gen) | Real-time procedural terrain with biomes, water & day/night cycle |
| 009 | **Markdown Deck** | [Launch](https://vadaski.github.io/markdown-deck/) | [GitHub](https://github.com/Vadaski/markdown-deck) | Markdown to stunning presentations with code, math & diagrams |
| 010 | **FluxState** | [Launch](https://vadaski.github.io/flux-state/) | [GitHub](https://github.com/Vadaski/flux-state) | Visual state machine designer with XState/Zustand code generation |

## How These Were Built

```
Human: "构建一个 NASA 风格的实时仪表盘"  (one sentence)
                    ↓
         va-wish-engine (Opus 4.6)
         Converts wish → TaskUnit JSON spec
                    ↓
         codex (gpt-5.3-codex)
         Implements the full project autonomously
                    ↓
         VA Auto-Pilot
         Iterates: quality gates, UI polish, deployment config
                    ↓
         GitHub Actions → GitHub Pages
         Live in minutes
```

**No human wrote a single line of code.** Every project was:
1. **Wished** — a single Chinese sentence describing the desired product
2. **Specified** — va-wish-engine generated a complete TaskUnit with acceptance criteria
3. **Implemented** — codex built the entire project from scratch
4. **Iterated** — VA Auto-Pilot polished UI/UX and ensured build quality
5. **Deployed** — GitHub Actions CI/CD to GitHub Pages

## The VA Stack

| Layer | Tool | Role |
|-------|------|------|
| Wish | [va-wish-engine](https://github.com/nicepkg/va-wish-engine) | Natural language → machine-verifiable TaskUnit |
| Execute | [va-auto-pilot](https://github.com/nicepkg/auto-pilot) | Autonomous sprint loop with quality gates |
| Implement | codex / claude | Frontier model agents that write the code |

## Repository Structure

```
va-wish-list/
├── wishes/              10 TaskUnit JSON specifications
│   ├── WISH-001-va-mission-control.json
│   ├── WISH-002-chronoscape.json
│   └── ...
├── projects/            10 complete, deployable web applications
│   ├── va-mission-control/
│   ├── chronoscape/
│   └── ...
├── .va/wishes/          Wish journal & audit trail
└── README.md            This file
```

## Tech Stack Across Projects

- **React 19** + **TypeScript** (all projects)
- **Tailwind CSS v4** (all projects)
- **Vite** (all projects)
- **Three.js** / @react-three/fiber (Chronoscape, TerraGen)
- **D3.js v7** (DataSculpt)
- **Web Audio API** (SonicType)
- **Canvas 2D** (Code Cinema, Pixel Forge, Regex Realm)
- **CodeMirror 6** + KaTeX + Mermaid (Markdown Deck)
- **ReactFlow** (FluxState)
- **Framer Motion** (VA Mission Control)

## License

MIT
