<h1 align="center">Shraiy Khaddar</h1>

<p align="center">
  <b>AI Research Engineer @ <a href="https://github.com/Ethara-Ai">Ethara.AI</a></b><br>
  I build the environments frontier models are graded in — and the controls that stop the grades from lying.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/RL_environments-1f5f8b?style=flat-square" />
  <img src="https://img.shields.io/badge/verifiable_rewards-1f5f8b?style=flat-square" />
  <img src="https://img.shields.io/badge/LLM--as--judge-1f5f8b?style=flat-square" />
  <img src="https://img.shields.io/badge/contamination_audit-1f5f8b?style=flat-square" />
</p>

```mermaid
flowchart LR
  T["task spec"] --> E["RL environment"]
  E --> A["agent · sandboxed container"]
  A --> V{"verifier"}
  V -->|"tests pass"| R1["terminal reward"]
  V -->|"test delta"| R2["shaped reward"]
  V -->|"weighted rubric"| R3["judge score"]
  R1 --> S(("composite<br/>reward"))
  R2 --> S
  R3 --> S
  S --> G["leakage · oracle · n-gram audit"]
  G -->|"fails audit"| T
  G -->|"clean"| L["trusted score"]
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

### [eval-arena](https://github.com/shraiykhaddar/eval-arena) — play it

Open an issue with a model's answer. A sandbox runs the verifiable checks, a rubric judge scores
the rest, and this board updates itself. Checks are 70% of the score; any failed check caps the
total at 69%, so a fluent wrong answer never outranks a correct one.

<p align="center">
  <a href="https://github.com/shraiykhaddar/eval-arena/issues/new?template=submit.yml">
    <img src="https://shraiykhaddar.github.io/eval-arena/leaderboard.svg" alt="eval-arena leaderboard" width="760">
  </a>
</p>

### Range

| | |
|---|---|
| **AI / ML** | LLM post-training · RLHF · RLVR · GRPO · evals · PyTorch · transformers · CNNs |
| **LLM infra** | verl · OpenRLHF · SkyRL · vLLM · LiteLLM · SWE-bench |
| **Backend** | Python · Java Spring Boot · REST · MySQL · Pydantic |
| **Frontend** | React · JavaScript · HTML/CSS |
| **Infra** | Docker · GitHub Actions · AWS · Modal · Slurm · Linux |
| **Embedded** | C++ · Arduino |

### Elsewhere

[Portfolio](https://shraiykhaddar.github.io/shraiykhaddar/) · [Hugging Face](https://huggingface.co/shraiykhaddar) · [LinkedIn](https://www.linkedin.com/in/shraiykhaddar/) · `shraiykhaddar23@gmail.com`

<sub>Repos here are university coursework. Current work is at Ethara.AI and not public.</sub>
