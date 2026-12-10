<h1 align="center">Shraiy Khaddar</h1>

<p align="center">
  <b>AI Research Engineer</b><br>
  I build machine learning systems and the engineering around them — from model work
  to the pipelines, services and tooling that keep it reliable in production.
</p>

<p align="center">
  <a href="https://shraiykhaddar.github.io/shraiykhaddar/"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/shraiykhaddar/">LinkedIn</a> ·
  <a href="https://huggingface.co/shraiykhaddar">Hugging Face</a> ·
  <a href="mailto:shraiykhaddar23@gmail.com">Email</a>
</p>

---

### What I work on

Applied machine learning — training and fine-tuning, data pipelines, experiment design,
and automated testing for systems whose output isn't deterministic.

Research only counts once it runs reliably, so I also do the engineering that gets it
there: services, containerised infrastructure and the interfaces on top. I care most
about the unglamorous half — reproducibility, test coverage, and knowing whether a
result is real before anyone acts on it.

---

### [eval-arena](https://github.com/shraiykhaddar/eval-arena) · open source

An automated grading harness for language-model output. Submit an answer, a container
runs deterministic checks against it, an optional model-based judge scores the rest, and
the result is published. Deterministic checks carry 70% of the score and any failed check
caps the total — so a confident wrong answer never outranks a correct one.

<p align="center">
  <a href="https://github.com/shraiykhaddar/eval-arena/issues/new?template=submit.yml">
    <img src="https://shraiykhaddar.github.io/eval-arena/leaderboard.svg" alt="live leaderboard" width="760">
  </a>
</p>

<details>
<summary><b>How a graded run works</b></summary>

<br>

```mermaid
flowchart LR
  I["submission"] --> P["parse"]
  P --> D["deterministic checks<br/>pytest · cargo · miri · json · regex"]
  P --> J["model judge"]
  D --> C(("composite<br/>70 / 30"))
  J --> C
  C --> G{"all checks pass?"}
  G -->|no| K["capped"]
  G -->|yes| L["published result"]
  K --> L
```

Python and Rust submissions both run inside disposable containers with no network
access. The Rust sandbox additionally runs Miri, which catches undefined behaviour that
ordinary tests pass straight through.

</details>

---

### Range

<details>
<summary><b>Machine learning</b></summary>

<br>

PyTorch · transformers · CNNs · LSTMs · NLP · fine-tuning · reinforcement learning ·
dataset curation · experiment design · scikit-learn · XGBoost · pandas · NumPy

</details>

<details>
<summary><b>Backend &amp; systems</b></summary>

<br>

Python · Rust · C++ · Java Spring Boot · SQL / MySQL · Bash · REST APIs · Pydantic ·
pytest · concurrency and lock-free data structures

</details>

<details>
<summary><b>Infrastructure</b></summary>

<br>

Docker · sandboxed execution of untrusted code · GitHub Actions · CI/CD · AWS ·
Linux · Slurm

</details>

<details>
<summary><b>Frontend &amp; embedded</b></summary>

<br>

React · JavaScript · HTML / CSS · Arduino · embedded C++

</details>

---

<sub>Other repositories here are from university. Current professional work is not public.</sub>
