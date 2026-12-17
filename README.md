<p align="center">
  <img src="shaivsaga.gif" width="320" alt="Animated monochrome ASCII portrait of shaivsaga">
</p>

<h1 align="center"><code>shaivsaga█</code></h1>

<p align="center">
  Markus Johan S. Pattung<br>
  <sub>Philippines &nbsp;·&nbsp; formal verification, systems, AI coding agents</sub>
</p>

<p align="center">
  <a href="https://github.com/shaivsaga/formal-conjectures-proofs">formal-conjectures-proofs</a> &nbsp;·&nbsp;
  <a href="https://dsct.dev">TaskTracker</a> &nbsp;·&nbsp;
  <a href="https://observely.vercel.app/">Observely</a> &nbsp;·&nbsp;
  <a href="https://x.com/shaivsaga">X</a>
</p>

## `~/about`

I’m Markus. I build software that people actually use and agent pipelines that have to prove their own work, then go looking for how the layer underneath behaves.

I learn fastest by shipping something, putting a real checker in front of it—the Lean 4 kernel, TLA+/TLC, or an out-of-distribution eval split—and fixing what breaks. Lately that has been autonomous Lean 4 proof search in Rust, a formally checked class task app, and an offline scam-SMS detector.

## `~/projects`

### `01` formal-conjectures-proofs & Conjection

A public repository of machine-checked Lean 4 / Mathlib proofs staged for upstream formalization efforts, driven by **Conjection**—my private Rust + Lean 4 autonomous proof-search engine. Nothing merges unless the Lean kernel accepts it.

```text
upstream  google-deepmind/formal-conjectures
          PR #10111 (OEIS A363102) merged · PR #9930 (Erdős #886) merged
public    verified Lean 4 / Mathlib proof bundles & toolchain migrations
engine    Conjection (private) · Rust · Lean 4 · Tantivy BM25
runtime   Bubblewrap (bwrap) sandboxes · multi-agent orchestration
verify    Lean 4 kernel type-checker · automated regression suite
```

[repo](https://github.com/shaivsaga/formal-conjectures-proofs) · [merged PR #10111](https://github.com/google-deepmind/formal-conjectures/pull/10111) · [open PR #9930](https://github.com/google-deepmind/formal-conjectures/pull/9930)

### `02` TaskTracker

Deadlines, quizzes, exams, and announcements for a real class, in one place. An administrator publishes tasks; each student’s own progress stays local to their device. Built to stay simple on the surface and strict underneath.

```text
stack     PHP · JavaScript · nginx · Azure App Service
data      zero-DB JSON storage · per-device task status
verify    TLA+/TLC state-invariant model checking
tests     612 CI tests (222 Node.js · 240 PHP · 150 browser)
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
languages  Rust · Lean 4 · Python · TypeScript · JavaScript · PHP · Kotlin · C++
verify     Lean 4 · Mathlib · TLA+ / TLC · Playwright
systems    Linux · Bubblewrap (bwrap) · Tantivy · nginx · Git · Azure · Vercel
ml         scikit-learn · TF-IDF · logistic regression
agents     multi-model orchestration · Codex · Claude Code · OpenCode
```

## `~/now`

```text
proving    autonomous Lean 4 proof search & toolchain migrations in Conjection
agents     long-running coding loops with sandboxes and human approval gates
linux      tuning a custom Linux workstation (systemd slices, zram, power/thermal limits)
off-clock  NBA hoops & Houston Rockets basketball
```

```text
 README.md  ·  utf-8  ·  Philippines
shaivsaga@github:~$ █
```
