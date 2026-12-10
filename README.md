### Sugeerth Murugesan

**ML Engineer / Scientist · Vision, Multimodal & Agentic AI**

I build models that see and act, agents that improve them, and verifiers that check whether they really got better. Each project below runs from a clean clone or in the browser, and every number traces to a committed result.

#### Capstones

**[Agentic Post-Training (Rung)](https://github.com/sugeerth/agentic-post-training)**: a small LLM teaches itself to use a calculator on multi-step word problems, with no human labels. Five agents run the loop: curriculum, actor, verifier, a GRPO + LoRA learner, and an assessor on a fixed held-out suite. On Qwen2.5-0.5B, 60 steps and 36 minutes on an Apple M3 Pro, held-out accuracy went from **37.5% to 60.0%** (+22.5 pts, 95% CI +15.0 to +30.8). [Replay the run](https://sugeerth.github.io/agentic-post-training/demo.html) · [results](https://sugeerth.github.io/agentic-post-training/results.html)

**[Prism](https://sugeerth.github.io/prism/)**: an explorer that traces a prediction inside models up to 120B parameters, to show why a model answered the way it did.

#### Selected work

| | Project | What it shows |
|---|---|---|
| Agents | [ARC-AGI Solver](https://github.com/sugeerth/arc-agi-solver) · [live demo](https://sugeerth.github.io/arc-agi-solver/) | Parallel LLM coding agents write a `solve()` program per task. A sandboxed verifier counts it only if it reproduces every training pair and the hidden test output. 22 of 23 curated eval tasks solved; a Qwen2.5-1.5B zero-shot baseline solves 0 of 10. The live demo runs the agents in your browser on WebGPU. |
| Agents | [AgentDiff](https://github.com/sugeerth/agentdiff) · [dashboard](https://sugeerth.github.io/agentdiff/) | `git diff` for agent runs. It compares two trajectories step by step and names the step where one went wrong. MIT, no dependencies. |
| Agents | [Text-to-SQL Agent](https://github.com/sugeerth/text-to-sql-agent) · [live](https://sugeerth.github.io/text-to-sql-agent/) | Schema-aware prompt, read-only guard and an error-fed repair loop: 2/10 with a naive prompt, 10/10 with the agent, about 1 s P50. |
| Vision | [CLIP Image Search](https://github.com/sugeerth/clip-vlm-101) · [live](https://sugeerth.github.io/clip-vlm-101/) | Image and text search with a real CLIP model in your browser, in about 600 lines. The same design scales to 690k real vectors: OPQ at 64 bytes a vector (32x smaller than float32) plus a short exact re-rank holds recall@10 at 0.92, and a 100k slice is searchable in the browser. |
| Multimodal | [GPU Training Lab](https://github.com/sugeerth/gpu-training-notebooks) · [site](https://sugeerth.github.io/gpu-training-notebooks/) | Multi-GPU notebooks sized for Kaggle's free 2xT4: SFT, LoRA/QLoRA, DPO/GRPO, vision-language fine-tuning, and a serving track. |
| Post-training | [post-training-lab](https://github.com/sugeerth/post-training-lab) | SFT, DPO and GRPO from the loss function up: DPO written by hand and checked against TRL, a laptop walkthrough, and a full pipeline. |

<details>
<summary><b>More</b></summary>

- [self-improving-agents](https://github.com/sugeerth/self-improving-agents): propose a change, measure it on held-out data, keep it only if the score moved
- [self-correcting-agents](https://github.com/sugeerth/self-correcting-agents) · [demo](https://sugeerth.github.io/self-correcting-agents/): a bounded generate, validate, critique and repair loop with executable checks
- [llm-router](https://github.com/sugeerth/llm-router) · [live](https://sugeerth.github.io/llm-router/): an in-browser router over 12 models with a cheapest-first cascade
- [multimodal-training-sweep](https://github.com/sugeerth/multimodal-training-sweep): parallel training sweeps with a stall-recovery watchdog
- [sglang-vllm-playground](https://github.com/sugeerth/sglang-vllm-playground): TTFT and throughput benchmarks against your own inference servers

</details>

Writing and more projects at **[sugeerth.github.io](https://sugeerth.github.io/)** · PhD in Computer Science, UC Davis
