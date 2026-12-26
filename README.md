# Aobo Han · 韩奥博 (Phoenix)

I study computer science at **Fudan University** (Honors Program / 拔尖班). I build AI applications and contribute to Python developer tools. My favorite tests start with a failure: a tool times out, a search finds nothing, or a refactoring stops halfway through.

## Two places to start

**[agent-loop-lab](https://github.com/aobo-han/agent-loop-lab) · How does an agent decide when to stop?**

I built a Python agent loop from scratch. Watch a tool compute `6 × 7`, then follow the loop through retries, tool approvals, and SQLite memory. The deterministic examples run without an API key.

[Run the examples](https://github.com/aobo-han/agent-loop-lab#run-deterministic-examples) · [Trace the design decisions](https://github.com/aobo-han/agent-loop-lab/blob/main/docs/VERSIONS.md) · [Compare context strategies (v0.12)](https://github.com/aobo-han/agent-loop-lab/blob/main/docs/RESEARCH_V012.md#exploratory-pilot-and-final-results) · [Verify results offline](https://github.com/aobo-han/agent-loop-lab/blob/main/docs/experiments/v012-2026-12-15/README.md#offline-check)

**[cat-cat-cat](https://github.com/aobo-han/cat-cat-cat) · What if the cat isn't in the archive?**

Our campus app helps students identify cats and share sightings. It can report an uncertain match or an unknown cat. I led a team of five and worked on the React web app, FastAPI backend, WeChat mini program, and CI.

[Watch the 75-second demo](https://github.com/aobo-han/cat-cat-cat/releases/tag/v2026.12.13-finals-demo) · [My role](https://github.com/aobo-han/cat-cat-cat/blob/main/CONTRIBUTIONS.md) · [Team evaluation on public images](https://github.com/aobo-han/cat-cat-cat/blob/main/docs/validation/REFERENCE_COVERAGE_20261101.md)

## Selected upstream contributions

| Project | Merged fix and regression test |
| --- | --- |
| [PyCQA / flake8-bugbear](https://github.com/PyCQA/flake8-bugbear/pull/742) | Catch late binding when a closure captures a name assigned in a loop with `:=`. |
| [python-rope / rope](https://github.com/python-rope/rope/pull/1025) | Undo completed changes in reverse order when a refactoring fails partway through. |
| [PrismorSec / prismor](https://github.com/PrismorSec/prismor/pull/1286) | Keep a transcript eligible for retry after a transient SQLite write failure. |
| [awslabs / cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator/pull/1710) | Return HTTP 501 from the default GET stream when the optional AG-UI dependency is missing. |

## More experiments

- [bidding-game](https://github.com/aobo-han/bidding-game) — A salary negotiation simulator. Rules drive the game; the what-if panel shows estimates. [Follow one simulated negotiation](https://github.com/aobo-han/bidding-game/blob/main/scripts/run_demo.py#L42).
- [agent-collab-protocol](https://github.com/aobo-han/agent-collab-protocol) — A bilingual RFC on sharing facts, assumptions, and decisions without sharing private transcripts. [Read the draft](https://github.com/aobo-han/agent-collab-protocol/blob/master/protocol.md) · [中文版](https://github.com/aobo-han/agent-collab-protocol/blob/master/README.zh-CN.md).
- [Chovy](https://github.com/aobo-han/chovy-hackathon) — A team hackathon prototype that stages a product debate over server-sent events using sample data.
