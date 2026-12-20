<p align="center">
  <img src="shaivsaga.gif" width="320" alt="Animated monochrome ASCII portrait of shaivsaga">
</p>

<h1 align="center"><code>shaivsaga█</code></h1>

<p align="center">
  Markus Johan S. Pattung<br>
  <sub>Philippines &nbsp;·&nbsp; formal verification, systems, AI coding agents</sub>
</p>

<p align="center">
  <a href="[https://github.com/shaivsaga/conjection](https://github.com/shaivsaga/conjection)">conjection</a> &nbsp;·&nbsp;
  <a href="[https://github.com/shaivsaga/formal-math-shelf](https://github.com/shaivsaga/formal-math-shelf)">formal-math-shelf</a> &nbsp;·&nbsp;
  <a href="[https://github.com/shaivsaga/formal-conjectures-proofs](https://github.com/shaivsaga/formal-conjectures-proofs)">formal-conjectures-proofs</a> &nbsp;·&nbsp;
  <a href="[https://dsct.dev](https://dsct.dev)">TaskTracker</a> &nbsp;·&nbsp;
  <a href="[https://observely.vercel.app/](https://observely.vercel.app/)">Observely</a> &nbsp;·&nbsp;
  <a href="[https://x.com/shaivsaga](https://x.com/shaivsaga)">X</a>
</p>

## `~/about`

I’m Markus. I build software that people actually use and agent pipelines that have to prove their own work, then go looking for how the layer underneath behaves.

I learn fastest by shipping something, putting a real checker in front of it—the Lean 4 kernel, TLA+/TLC, or an out-of-distribution eval split—and fixing what breaks. Lately that has been open-core Lean 4 verification and Linux sandboxing in Rust, a formally checked class task app, and an offline scam-SMS detector.

## `~/projects`

### `01` Conjection, formal-math-shelf & formal-conjectures-proofs

An open-core Rust + Lean 4 verification and sandboxing stack (`conjection`, with orchestration kept private), paired with a Zenodo-archived shelf of standalone formalized bounds (`formal-math-shelf`) and machine-checked proofs staged for upstream formalization efforts (`formal-conjectures-proofs`). Nothing ships unless the Lean kernel and independent replay accept it.

```text
upstream  google-deepmind/formal-conjectures
          5 merged PRs (#10520, #10519, #10518, #10111, #9930) · 1 open (#10816)
registry  PALOMAR-2026-12-19-000147 (6 Tier-S formalizations, triple-kernel verified)
shelf     formal-math-shelf v0.5.0 · DenseHalfK4Free (< 0.0671, 9,869 lines, Zenodo DOI)
          Erdős #256 · WOWII 103/181/327 · MonomialCayleyGraphs · FactorialSeparation
sandbox   shaivsaga/conjection (open-core) · zero-dep Rust (unsafe_code = "forbid")
          bwrap --unshare-net · cgroup v2 · 46.3–49.6% cold RSS drop · 91–131 ms OOM kill
verify    Lean 4 kernel · leanchecker · anti-gaming pp.all parity · standard axioms only
eval      token_eval ablation: -38.91% scoped repairs · +19.48% live (kill-switch active)
```

[conjection](https://github.com/shaivsaga/conjection) · [formal-math-shelf](https://github.com/shaivsaga/formal-math-shelf) · [Zenodo DOI](https://doi.org/10.5281/zenodo.25446410) · [proofs repo](https://github.com/shaivsaga/formal-conjectures-proofs) · [merged PR #10111](https://github.com/google-deepmind/formal-conjectures/pull/10111) · [merged PR #9930](https://github.com/google-deepmind/formal-conjectures/pull/9930) · [open PR #10816](https://github.com/google-deepmind/formal-conjectures/pull/10816)

### `02` TaskTracker

Deadlines, quizzes, exams, and announcements for a real class, in one place. An administrator publishes tasks; each student’s own progress stays local to their device. Built to stay simple on the surface and strict underneath.

```text
stack     PHP · JavaScript · nginx · Azure App Service
data      zero-DB JSON storage · per-device task status
verify    TLA+/TLC state-invariant model checking
tests     617 CI tests (226 Node.js · 240 PHP · 151 Playwright E2E)
security  15/15 compliance checks · access controls · HTTP headers
views     calendar · board · list · done · past
```

[source](https://github.com/shaivsaga/TaskTracker) · [live: dsct.dev](https://dsct.dev)

### `03` Observely

A privacy-first scam-SMS detector that scores messages locally on-device, shows which words and rules triggered the warning, and sends the text nowhere.

```text
model     TF-IDF + logistic regression · 8 deterministic rules
android   Kotlin · zero INTERNET permission
web       React · TypeScript · Vite
eval      cross-dataset precision / recall · false-positive analysis
```

The part I learned the most from was evaluation, not the model. Versions that looked strong on familiar data slipped on shifted datasets, which sent me into thresholds, features, and false alarms.

[source](https://github.com/shaivsaga/observely-submission) · [live demo](https://observely.vercel.app/) · [write-up](https://github.com/shaivsaga/observely-submission/blob/main/SUBMISSION.md)

## `~/stack`

```text
languages  Rust · C++ · Lean 4 · Python · TypeScript · JavaScript · PHP · Kotlin
verify     Lean 4 · Mathlib · leanchecker · TLA+ / TLC · Playwright
systems    Linux · Bubblewrap (bwrap) · cgroup v2 · Tantivy · nginx · Git · Azure · Vercel
ml         scikit-learn · TF-IDF · logistic regression
agents     multi-model orchestration · sandboxing · deterministic verification harnesses
```

## `~/now`

```text
proving    open-core Lean 4 verification, hybrid C++20/Lean bounds & upstream formalizations
agents     sandboxed coding loops with cgroup v2 limits, token ablations & approval gates
linux      tuning a custom Linux workstation (systemd slices, zram, power/thermal limits)
off-clock  NBA hoops & Houston Rockets basketball
```

```text
 README.md  ·  utf-8  ·  Philippines
shaivsaga@github:~$ █
```