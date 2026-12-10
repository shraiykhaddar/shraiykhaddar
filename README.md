<h1 align="center">Shraiy Khaddar</h1>

<p align="center">
  <b>AI Research Engineer @ <a href="https://github.com/Ethara-Ai">Ethara.AI</a></b><br>
  I build the environments frontier models are graded in — and the controls that stop the grades from lying.
</p>

<p align="center">
  <img src="https://shraiykhaddar.github.io/eval-arena/terminal.svg" alt="eval-arena running a graded submission" width="760">
</p>

---

### [eval-arena](https://github.com/shraiykhaddar/eval-arena) · an open benchmark you can play

Open an issue with a model's answer. A container runs the verifiable checks, a rubric judge
scores the rest, the board updates itself. Checks are 70% of the score and any failed check
caps the total at 69% — a fluent wrong answer never outranks a correct one.

<p align="center">
  <a href="https://github.com/shraiykhaddar/eval-arena/issues/new?template=submit.yml">
    <img src="https://shraiykhaddar.github.io/eval-arena/leaderboard.svg" alt="live leaderboard" width="760">
  </a>
</p>

<details>
<summary><b>Three attempts at a task frontier models can't solve — all three saturated</b></summary>

<br>

| task | axis | claude-opus-5-5 | gpt-6-luna | gemini-4-neon |
|---|---|:--:|:--:|:--:|
| `ledger-core` | decimal exactness, zero-sum invariants, 33 cases | 100% | 100% | 100% |
| `scheduler-issues` | 6 interlocking bugs, buggy baseline fails 16/28 | 100% | 100% | 100% |
| `spsc-ring` | unsafe Rust, UB caught by Miri | 100% | 100% | 100% |

The constraint turned out to be structural, not a shortage of difficulty. Auto-verification
needs an unambiguous spec, and implementing an unambiguous spec is exactly where these models
are strongest. What's left — scale beyond context, compounding execution feedback, genuine
ambiguity — is the part that resists clean verification. That tension is the real problem in
benchmark design.

*n=1 per model, single-shot CLI defaults. Not agentic mode.*

</details>

---

### How a graded run works

```mermaid
flowchart LR
  I["issue · task + model + answer"] --> P["parse"]
  P --> D["deterministic checks<br/>pytest · cargo · miri · json · regex"]
  P --> J["rubric judge"]
  D --> C(("composite<br/>70 / 30"))
  J --> C
  C --> G{"all checks pass?"}
  G -->|no| K["capped at 69%"]
  G -->|yes| L["leaderboard"]
  K --> L
```

```python
class Benchmark:
    def is_trustworthy(self) -> bool:
        return not any([
            self.answers_leak_through_git_history(),
            self.oracles_accept_wrong_solutions(),
            self.specs_drift_between_tasks(),
            self.train_set_contaminates_eval(),
        ])
```

> Most benchmarks return `True` without checking. That's the job.

---

### Range

<details>
<summary><b>AI / ML</b> — post-training, RL, evaluation</summary>

<br>

LLM post-training · RLHF · RLVR · GRPO · reward modeling · verifiable rewards ·
agentic RL environments · LLM-as-judge and rubric grading · pass@k · difficulty calibration ·
contamination auditing · leakage defence · dataset curation · PyTorch · transformers · CNNs

`verl` · `OpenRLHF` · `SkyRL` · `vLLM` · `LiteLLM` · `SWE-bench` · `Hugging Face`

</details>

<details>
<summary><b>Systems &amp; backend</b> — Python, Rust, Java</summary>

<br>

Python · Rust (unsafe, atomics, Miri) · C++ · Java Spring Boot · SQL / MySQL · Bash ·
REST APIs · Pydantic · pytest

</details>

<details>
<summary><b>Infrastructure</b> — containers and CI</summary>

<br>

Docker · sandboxed untrusted execution · GitHub Actions · AWS · Modal · Slurm · Linux

</details>

<details>
<summary><b>Frontend &amp; embedded</b></summary>

<br>

React · JavaScript · HTML / CSS · Arduino · embedded C++

</details>

---

[Portfolio](https://shraiykhaddar.github.io/shraiykhaddar/) · [Hugging Face](https://huggingface.co/shraiykhaddar) · [LinkedIn](https://www.linkedin.com/in/shraiykhaddar/) · `shraiykhaddar23@gmail.com`

<sub>Other repos here are university coursework. Current work is at Ethara.AI and not public.</sub>
