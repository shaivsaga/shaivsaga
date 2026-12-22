<p align="center">
  <img src="shaivsaga.gif" width="320" alt="Animated monochrome ASCII portrait of shaivsaga">
</p>

<h1 align="center"><code>shaivsaga█</code></h1>

<p align="center">
  Markus Johan S. Pattung<br>
  <sub>Student developer in the Philippines &nbsp;·&nbsp; Rust, Python, TypeScript, Lean 4</sub><br>
  <sub>Looking for a remote software internship, full time from May 2027</sub>
</p>

<p align="center">
  <a href="https://github.com/shaivsaga/conjection">Conjection</a> &nbsp;·&nbsp;
  <a href="https://github.com/shaivsaga/TaskTracker">TaskTracker</a> &nbsp;·&nbsp;
  <a href="https://observely.vercel.app/">Observely</a> &nbsp;·&nbsp;
  <a href="https://github.com/shaivsaga/formal-math-shelf">Formal Math Shelf</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/markus-pattung/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://x.com/shaivsaga">X</a>
</p>

## `~/about`

I’m Markus. I build software people actually use, and AI agent pipelines that have to prove their own work.

I learn fastest by shipping something, putting a real test in front of it and fixing what breaks. So far that’s a deadline app my class uses, a scam-text detector that runs offline, and a sandbox that checks math proofs written by AI.

## `~/projects`

### `01` Conjection

AI can write a convincing math proof that’s wrong. Conjection runs the proof in a locked-down Linux sandbox, then checks that it really proves what was asked. The sandbox and checking tools are open source. The part that runs the AI agents is private.

```text
sandbox   Rust, standard library only · no network · memory and time limits (bwrap, cgroup v2)
checks    Lean 4 kernel · independent replay · same statement · standard axioms only
upstream  7 merged pull requests linking checked proofs in google-deepmind/formal-conjectures
```

[source](https://github.com/shaivsaga/conjection) · [merged pull requests](https://github.com/google-deepmind/formal-conjectures/pulls?q=is%3Apr+author%3Ashaivsaga+is%3Amerged) · [proofs](https://github.com/shaivsaga/formal-conjectures-proofs)

### `02` TaskTracker

My class’s deadlines were scattered across group chats. Now I publish a task once and everyone sees what’s due. There are no student accounts, and each person’s progress stays in their own browser.

```text
stack     JavaScript · PHP · nginx · Azure App Service · no database
safety    an old draft can’t overwrite a newer one, checked with a TLA+ model
tests     226 Node.js tests · 240 PHP assertions · 151 browser checks
```

[source and screenshots](https://github.com/shaivsaga/TaskTracker)

### `03` Observely

A scam-text detector that shows which words and rules set off the warning, and never sends the message anywhere. I was the only engineer on a team of three. It won an Excellence Award at the Veritas AI hackathon.

```text
model     TF-IDF + logistic regression · 8 warning-sign rules
apps      Android (Kotlin, no internet permission) · web (React, TypeScript)
result    caught 69% of scams in 655 messages it had never seen, with 7 false alarms
```

On familiar data the filter caught 87%. That drop taught me more than the model did, so the lower number is the one I report.

[source](https://github.com/shaivsaga/observely-submission) · [live demo](https://observely.vercel.app/) · [write-up](https://github.com/shaivsaga/observely-submission/blob/main/SUBMISSION.md)

### `04` Formal Math Shelf

Math results written in Lean 4, where the computer checks every step. Each one says what it proves, what it doesn’t and how to check it again. None of it has been peer reviewed yet.

[source](https://github.com/shaivsaga/formal-math-shelf) · [archive on Zenodo](https://doi.org/10.5281/zenodo.25416057)

## `~/stack`

```text
languages  Rust · Python · TypeScript · JavaScript · C++ · PHP · Kotlin · Lean 4
web        React · Vite · Node.js · nginx · Azure · Vercel
systems    Linux · Bubblewrap · cgroup v2 · Git · GitHub Actions
testing    Node.js test runner · headless Chromium · TLA+
ml         scikit-learn · TF-IDF · logistic regression
```

## `~/now`

```text
competing  SAIR Lean Kernel Challenge, Stage 2
building   sandboxed AI coding agents that can’t grade their own work
off-clock  tuning my Linux workstation, NBA hoops, Houston Rockets
```

```text
 README.md  ·  utf-8  ·  Philippines
shaivsaga@github:~$ █
```
