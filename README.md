I build the layer that decides whether an LLM run counted — validators, sandboxed verifiers, per-response scorecards, and traces you can read after the run. In [self-correcting-agents](https://github.com/sugeerth/self-correcting-agents), switching on the targeted critic takes text-to-SQL from 25.0% to 91.7% valid outputs (simulated engine, seed 42, max 3 attempts); swapping it for a generic critic recovers nothing and spends 2.50 mean attempts against 1.92.

No API keys: the committed benchmark tables regenerate from a clean clone. `python3 -m selfcorrect bench --domain sqlq --ablation --out /tmp/bench_sqlq` diffs byte-identical against the table in the repo, and `python3 agent_framework.py verify` re-executes every committed ARC `solve()` in the sandbox.

## Selected work

| Project | What it shows |
| --- | --- |
| [self-correcting-agents](https://github.com/sugeerth/self-correcting-agents) · [demo](https://sugeerth.github.io/self-correcting-agents/demo.html) | Validate → critique → repair loop with deterministic validators across invoice extraction, text-to-SQL, and computer use. The benchmark runs against a deterministic fault-injecting engine, not a live model; the two committed tables regenerate byte-identically. |
| [clip-vlm-101](https://github.com/sugeerth/clip-vlm-101) · [search demo](https://sugeerth.github.io/clip-vlm-101/) · [100k index](https://sugeerth.github.io/clip-vlm-101/scale.html) | One retrieval design carried from an exact-search core to an OPQ-compressed index the browser serves itself. OPQ at 64 bytes/vector plus a short exact re-rank holds recall@10 at 0.92 against exact float32 over 690k real vectors — 32× smaller. 40 Python tests, and 11 of the 12 Node suites pin the browser JS to its Python twin. |
| [simple_agent_tracer](https://github.com/sugeerth/simple_agent_tracer) | Captures multi-agent runs as a causal DAG in SQLite behind FastAPI + WebSocket, with a React dashboard and rule-based risk detectors (loops, tool thrashing, context overflow, reasoning collapse). Its adapter tails append-only Claude Code JSONL transcripts and rebuilds the DAG. The model-backed judge panel is sketched in `ARCHITECTURE.md`, not wired up. |
| [multimodal-training-sweep](https://github.com/sugeerth/multimodal-training-sweep) | A sweep orchestrator that runs training jobs as parallel subprocesses, detects stalled runs from their metric stream, and relaunches them at half the batch size, recording every run and intervention in SQLite. Any process that emits one JSON metric line per step plugs in; the trainer shipped in the repo is a stub that emits a simulated curve so the orchestrator can be exercised without GPUs. 22 tests, including a real-subprocess watchdog test with an injected clock. |
| [arc-agi-solver](https://github.com/sugeerth/arc-agi-solver) | ARC-AGI program synthesis judged by a sandboxed verifier: an LLM-written `solve()` counts only if it reproduces every training pair *and* the held-out test output, which is stripped from what the generator sees. 22 of 23 tasks verify from a clean clone — a curated small-grid subset, not a leaderboard score — where the 1.5B–3B local baselines solve 0. |

Also: [gpu-training-notebooks](https://github.com/sugeerth/gpu-training-notebooks) — SFT / LoRA / QLoRA / DPO / GRPO sized for Kaggle's free 2×T4.

Before this: research code for brain-network analysis and visualization ([ECoG-ClusterFlow](https://github.com/sugeerth/ECoG-ClusterFlow), [BrainModulyzer](https://github.com/sugeerth/BrainModulyzer)) — where the habit of making a system's internals inspectable comes from.

Longer write-ups at [sugeerth.github.io](https://sugeerth.github.io/). Open to Staff/Principal work on LLM evaluation and agent reliability — sugeerthmuru@gmail.com.
