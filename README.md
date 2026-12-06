# Shraiy Khaddar

**AI Research Engineer at Ethara.AI** — I work on how frontier language models get measured.

Most model claims rest on benchmarks, and most benchmarks are quietly broken: answers leak
through git history, test oracles accept wrong solutions, specifications drift between tasks,
and training data contaminates the eval set. I build the environments and the controls that
stop that happening.

### What I work on

- **Agentic RL environments** for long-horizon software-engineering tasks, with composite
  verifiable rewards — terminal outcomes, test-delta shaping, model-judge signals.
- **Evaluation harnesses** that drive agents inside sandboxed containers across multiple model
  providers, covering multimodal inputs and multi-step artifact generation.
- **Scoring engines** pairing deterministic probes (file, shell, regex) with LLM-as-judge
  grading — pass@k aggregation, difficulty calibration, per-run token and cost accounting.
- **Benchmark integrity**: leakage defence, oracle validation, n-gram contamination auditing.

### Stack

`Python` · `PyTorch` · `verl` · `OpenRLHF` · `SkyRL` · `vLLM` · `LiteLLM` · `SWE-bench` ·
`Docker` · `Modal` · `Slurm` · `AWS`

### A note on these repositories

My current work is at Ethara.AI and is not public. The repositories here are from my
university years — classical ML and deep-learning coursework — and they are not
representative of what I do now. Open work in evaluation and RL environments is in progress
and will appear here as it's published.

### Elsewhere

- Hugging Face — [@shraiykhaddar](https://huggingface.co/shraiykhaddar)
- LinkedIn — [in/shraiykhaddar](https://www.linkedin.com/in/shraiykhaddar/)
- Email — shraiykhaddar23@gmail.com
