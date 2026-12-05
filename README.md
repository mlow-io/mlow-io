### Matthew Brooks — Nashville, TN

I build healthcare data tools and native macOS applications, with a focus on reliable data workflows, local search, and performance.

**[Engineering case studies](https://mlow-io.github.io/case-studies/)**: measured before/after write-ups, with costs reported next to wins — moving embeddings out of a hot SQLite table (2–3× faster metadata scans, ~10% slower vector loads), why the fastest Swift task priority used 2.8× more energy per job, and why a column-first image resize loop ran 1.3×–1.8× slower under cache pressure.

**Healthcare data**
- [**Provider Data Workbench**](https://github.com/mlow-io/provider-data-workbench) · [live demo](https://mlow-io.github.io/provider-data-workbench/)
  Provider-directory review console (`Python · FastAPI · SQLite · React · TypeScript`). Corrections are scoped to one office and backed by original source evidence; candidate promotion and directory publication stay separate; incomplete deliveries are held automatically; includes a deterministic 7-case operations-agent evaluation harness.
- [**Provider Network Intake**](https://github.com/mlow-io/provider-network-intake)
  Zero-dependency Python + MCP library for messy provider rosters. A person (or an AI agent, which can only propose) reviews an unfamiliar format once; the approved mapping then replays deterministically offline (`0.494 s` / 10k synthetic rows on M4).
- [**Nashville Hospital Evidence**](https://github.com/mlow-io/nashville-hospital-evidence)
  SQL/Python/Excel analysis of public CMS data for five Nashville hospitals: sparse archive diffs, discharge-weighted 2024 Medicare inpatient charges vs. payments, HCRIS/CERT reconciliations, and Medicare catchment (ZIP3 `370–385` TN origin with `<11` suppression kept `NULL`).

**macOS apps and local AI** (Swift, SwiftUI, Core ML/MLX, SQLite — works in progress)
- [**Lodestone**](https://github.com/mlow-io/lodestone-flow-lab)
  Native file finder and organizer: on-device meaning search, category suggestions you review, and journaled moves with undo.
- [**Photo Organizer (Swift)**](https://github.com/mlow-io/photo-organizer-swift) · [Python prototype](https://github.com/mlow-io/photo-organizer)
  Local photo engine with SigLIP2 embeddings, clustering and copy-only organization. Decoding each image once cut per-image time about 23% on a fixed benchmark; the prototype's [case study](https://github.com/mlow-io/photo-organizer/blob/main/CASE_STUDY.md) covers moving embeddings out of the hot SQLite table.
- [**Mac Energy Monitor**](https://github.com/mlow-io/mac-energy-monitor)
  Per-process CPU-energy recording and chip power estimates, with a CLI and a native record/compare app.
- [**Personal File Intelligence Kit**](https://github.com/mlow-io/personal-file-intelligence)
  Headless engine that lets AI agents search and organize files safely: immutable selections, reviewed proposals, journaled execution, verified undo, no delete path.

**Developer tools**
- [**ChatGPT Export Parser**](https://github.com/mlow-io/chatgpt-export-parser): dependency-free library/CLI that merges overlapping ChatGPT exports into one SQLite archive.
- [**Agent Handoff Skills**](https://github.com/mlow-io/agent-handoff-skills): recover and hand off local Codex, Claude Code and Antigravity sessions.

Seeking healthcare data, provider data operations, and software engineering roles in Middle Tennessee.
📬 matthewbrooks128@outlook.com
