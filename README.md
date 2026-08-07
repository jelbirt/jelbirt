## Jacob Elbirt

Software and data engineer working on financial systems: secure data pipelines, batch processing, and the integrations that regulated money movement runs on. I build AI-native, using LLM and agentic tooling across everything here, and I go deep enough on the models to integrate them safely rather than just call them.

By day I own Disbursements and Return of Title IV processing at DeVry University, where federal student aid for tens of thousands of students moves through batch pipelines I write and maintain. Off hours I build things that answer questions I actually have, and I try to kill my own ideas before believing them.

Dual B.S. Computer Science and B.B.A. Finance, Worcester State University. IEEE-published (CSCI 2023) for undergraduate research on data sonification.

### What I am building

<!-- PROJECTS:START -->

| Project | What it is |
| :--- | :--- |
| [split-signal](https://github.com/jelbirt/split-signal) | Can stock splits be predicted? Yes. Is that useful? No, and proving the second part honestly took more engineering than the model. 20 years of data, from-scratch NumPy logistic regression, lookahead guards. |
| [ticker-sentinel](https://github.com/jelbirt/ticker-sentinel) | A production Rule-of-40 stock scorecard that emails me before the open every trading day. Runs on GitHub Actions, detects what changed since the prior run, and has an LLM write the news brief under strict guardrails with a deterministic fallback. |
| [LLM-Skill-Build](https://github.com/jelbirt/LLM-Skill-Build) | A curated set of portable Agent Skills for Claude Code and other skills-compatible agents. Each does one job, and each was dogfooded in real work before it shipped. |
| [card-grade-scope](https://github.com/jelbirt/card-grade-scope) | Is this card worth grading? A deterministic expected-value engine with the AI confined to data acquisition, so every number in the verdict is auditable. |
| [LucidViz-Suite](https://github.com/jelbirt/LucidViz-Suite) | GPU-accelerated 3D network visualization in pure Rust: wgpu instanced rendering, MDS/Procrustes embedding, text-to-matrix pipelines. |
| [MyVibeDJ](https://github.com/jelbirt/MyVibeDJ) | Local-first Spotify playlist manager. FastAPI and SQLite, OAuth, packaged as a native desktop app for three platforms. |
| [AudioFY](https://github.com/jelbirt/AudioFY-Data) | Data sonification: hear your data instead of only seeing it, built as an accessible alternative to visual analysis. The research behind it was published at IEEE CSCI 2023. |
<!-- PROJECTS:END -->

### Client work

**IceSense** is a hockey coaching platform I built solo under contract for Ice Sense Hockey, LLC: an athlete-facing React Native and Expo mobile app plus a Next.js coach dashboard sharing a PostgreSQL backend, with row-level security enforcing coach, athlete, and parent access boundaries. Scoped, built, and delivered in about four months, then handed over with full IP assignment, which is why there is no repo link here. More detail on [LinkedIn](https://www.linkedin.com/in/jacob-elbirt-34a6b31a2/details/experience/).

### Working with

Python, SQL (Oracle, SQLite), Java and Spring, TypeScript and React, Rust, Bash and Korn shell, AWS, FastAPI, pandas and NumPy, GitHub Actions, and the Claude API and agentic tooling throughout.

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/jacob-elbirt-34a6b31a2/) · [IEEE publication](https://ieeexplore.ieee.org/document/10590509)

Open to conversations about data engineering, AI-native product work, and anything at the intersection of finance and systems.
