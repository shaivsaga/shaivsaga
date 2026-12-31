<p align="center">
  <img src="shaivsaga.gif" width="240" alt="Animated monochrome ASCII portrait of shaivsaga" />
</p>

<h1 align="center">Markus Pattung</h1>

<p align="center">
  I build Conjection, a harness that lets AI agents do math without grading their own work.<br />
  <code>shaivsaga</code> · <a href="https://www.linkedin.com/in/markus-pattung/">LinkedIn</a> · <a href="https://x.com/shaivsaga">X</a>
</p>

---

## Conjection

[Conjection](https://github.com/shaivsaga/conjection) is a harness for AI math research. Coding agents such as Claude Code and Codex call it from the command line. It runs their Lean 4 proofs inside a Linux sandbox and shows what was actually checked ([releases](https://github.com/shaivsaga/conjection/releases)).

The sandbox is written in standard-library Rust (`unsafe_code = "forbid"`) with Bubblewrap and cgroup v2 to block network access and cap memory and time. The checker compares the proved statement with the target in a fresh Lean process and lists every axiom it uses. Since v0.4.1 its results are diagnostic only, and Lean's own `comparator` makes the final call on a proof.

**Where it's going**

1. **v1.0, in progress:** a trust stamp, so a pass means the exact statement was proved and the agent couldn't fake it.
2. **Benchmark:** Claude, Codex and Antigravity on the same problems, with and without Conjection.
3. **Research toolkit:** one simple install with the tools an agent needs for longer proofs.
4. **Discovery engine:** solver searches that look for new results and hand back proofs Lean can check.

## Formal Proofs

| Project | What's in it |
| --- | --- |
| [**DenseHalfK4Free**](https://github.com/shaivsaga/formal-conjectures-proofs/tree/main/standalone/dense-half-k4-free) | AI-assisted Lean 4 proof of the 425/6498 dense-half bound for <i>K</i><sub>4</sub>-free graphs, conjectured by [Buczek, Grzesik and Kuc](https://arxiv.org/abs/2611.07082). Rebuilt from scratch and re-checked by an independent kernel ([paper](https://github.com/shaivsaga/formal-conjectures-proofs/blob/main/standalone/dense-half-k4-free/paper/The_Dense_Half_in_K4-Free_Graphs.pdf), not peer-reviewed). |
| [**formal-conjectures**](https://github.com/google-deepmind/formal-conjectures/pulls?q=is%3Apr+author%3Ashaivsaga+is%3Amerged) | 10 merged PRs in `google-deepmind/formal-conjectures` that link checked Lean 4 proofs, including [OEIS A363102](https://github.com/google-deepmind/formal-conjectures/pull/10111) and [Erdős #886](https://github.com/google-deepmind/formal-conjectures/pull/9930), plus [6 Palomar registry entries](https://palomar-registry.org/?q=Pattung). The proofs are in [formal-conjectures-proofs](https://github.com/shaivsaga/formal-conjectures-proofs). |
| [**formal-math-shelf**](https://github.com/shaivsaga/formal-math-shelf) | Standalone Lean 4 results ([Zenodo](https://doi.org/10.5281/zenodo.25416057)) stating what each proves, what it does not prove, and how to re-check it (not peer-reviewed). |

<details>
<summary>Other apps (TaskTracker, Observely)</summary>

- [**TaskTracker**](https://github.com/shaivsaga/TaskTracker) ([live](https://dsct.dev)): shared deadline app for 20 classmates across 10 subjects, with no student accounts and QR transfer between devices. It runs on PHP, JavaScript, nginx, and Azure App Service without a database, and I checked it with a TLA+ model and 617 automated checks (226 Node.js, 240 PHP, 151 browser).
- [**Observely**](https://github.com/shaivsaga/observely-submission) ([live demo](https://observely.vercel.app/), [write-up](https://github.com/shaivsaga/observely-submission/blob/main/SUBMISSION.md)): offline scam-text detector I built as the sole engineer on a team of three. It pairs a Kotlin Android app (no internet permission) with a React/TypeScript web app using TF-IDF, logistic regression, and 8 rules. In testing, the model without the rules caught 87% of scams on familiar data and 69% on 655 new messages, with 7 false alarms, so I report 69%.

</details>

<details>
<summary>Technical stack</summary>

- **Languages:** Rust, Lean 4, Python, TypeScript, JavaScript, C++, PHP, Kotlin
- **Web:** React, Vite, Node.js, nginx, Azure, Vercel
- **Systems:** Linux, Bubblewrap, cgroup v2, Git, GitHub Actions
- **Verification &amp; testing:** Lean 4, Mathlib, leanchecker, TLA+/TLC, Node.js test runner, Playwright
- **ML:** scikit-learn, TF-IDF, logistic regression

</details>

## Now

I am working on Conjection v1.0 and its trust stamp, which keeps coding agents away from the checker that grades them. Outside code, I configure my Linux workstation and watch NBA games (Houston Rockets). Feel free to reach out on [X](https://x.com/shaivsaga) or [LinkedIn](https://www.linkedin.com/in/markus-pattung/) if you want to chat or poke holes in my code.
