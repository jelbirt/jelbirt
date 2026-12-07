# Jacob Elbirt

Software and data engineer in financial systems. I build data pipelines, production apps, and AI tools that get checked before they get trusted: answers tied to their sources, numbers verified in code, sensitive data kept out of prompts, and a safe fallback when the model fails.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jacob--elbirt-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jacob-elbirt/)
[![IEEE CSCI 2023](https://img.shields.io/badge/IEEE-CSCI%202023-00629B?logo=ieee&logoColor=white)](https://ieeexplore.ieee.org/document/10590509)

## What I work on

- **Financial data pipelines:** federal student aid disbursement and Return of Title IV batch processing at DeVry University, for tens of thousands of students, under test, QA and production change control
- **LLM systems with guardrails:** grounded citations, numbers checked against source data, PII scrubbing, evals and tracing
- **Agent tooling:** unattended, sandboxed Claude Code pipelines, MCP servers, and portable Agent Skills
- **Full-stack products:** web and mobile apps built solo and shipped to real users

## Featured projects

<!-- PROJECTS:START -->

| Project | What it does | Built with |
| :--- | :--- | :--- |
| [tenq](https://github.com/jelbirt/tenq) | Cited briefs on what changed in a company's latest 10-Q or 10-K. Claude reads the filing through a read-only MCP server, and code checks every number against the filing's XBRL data before anything is sent. | Python, Claude Code, MCP, Langfuse |
| [ticker-sentinel](https://github.com/jelbirt/ticker-sentinel) | A stock scorecard that runs on GitHub Actions and is emailed before the market opens: Rule-of-40 and technical scoring, day-over-day change detection, and guardrailed LLM news briefs with a deterministic fallback. | Python, pandas, GitHub Actions |
| [contrib-pipeline](https://github.com/jelbirt/contrib-pipeline) | Finds and fixes small open source defects in sandboxed, unattended Claude Code sessions, then leaves a reviewed fix for a person to publish. Its first fix was merged into pydantic. | Bash, Python, Claude Code |
| [LLM-Skill-Build](https://github.com/jelbirt/LLM-Skill-Build) | Portable Agent Skills for Claude Code and other skills-compatible agents, each used in real work before it shipped. | Claude Code, Agent Skills |
| [split-signal](https://github.com/jelbirt/split-signal) | A research-backed index that predicts which US stocks will split, and shows why that is a different question from predicting returns. | Python, NumPy, pandas |
| [card-grade-scope](https://github.com/jelbirt/card-grade-scope) | Is this card worth grading? A deterministic expected-value engine, with AI limited to data gathering so every number in the verdict can be audited. | Python |
| [LucidViz-Suite](https://github.com/jelbirt/LucidViz-Suite) | GPU-accelerated 3D network visualization: instanced rendering, MDS and Procrustes embedding, and text-to-matrix pipelines. | Rust, wgpu |
<!-- PROJECTS:END -->

## Client and private work

These are private repositories, so there are no code links.

| Project | Status | What it is |
| :--- | :--- | :--- |
| Northeast Longhorns | Live | A strength and conditioning app for an AAU baseball organization. Coaches build and publish weekly training programs by team; players follow each workout with form videos and log their lifts. Next.js, TypeScript, PostgreSQL. |
| IceSense | Delivered&nbsp;2026 | A hockey coaching platform with a mobile app for athletes and a web dashboard for coaches, built under contract for Ice Sense Hockey, LLC. |
| Endgrain | Beta | A parametric 3D design app for end-grain cutting boards that runs entirely in the browser. A TypeScript geometry engine computes each design along with its cut list and materials bill, three.js renders it live, and a versioned codec stores the whole design in a shareable URL, with no backend. React, three.js, TypeScript. |
| clean-context | Prototype | A self-hosted gateway that scrubs sensitive data from LLM-bound traffic before it leaves the network, gated on a hand-labelled evaluation corpus. |

## Open source

### [xerj](https://github.com/xerj-org/xerj)

Rust search engine and MCP server for AI agents, and the search behind [tenq](https://github.com/jelbirt/tenq).

<table>
  <thead>
    <tr>
      <th align="left" width="370">Contribution</th>
      <th align="left" width="380">Pull requests</th>
      <th align="left" width="96">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Elasticsearch 8 API compatibility</td>
      <td><a href="https://github.com/xerj-org/xerj/pull/2930">#2930</a>, <a href="https://github.com/xerj-org/xerj/pull/2931">#2931</a>, <a href="https://github.com/xerj-org/xerj/pull/2938">#2938</a>, <a href="https://github.com/xerj-org/xerj/pull/2964">#2964</a>, <a href="https://github.com/xerj-org/xerj/pull/2973">#2973</a>, <a href="https://github.com/xerj-org/xerj/pull/3073">#3073</a>, <a href="https://github.com/xerj-org/xerj/pull/3321">#3321</a>, <a href="https://github.com/xerj-org/xerj/pull/3398">#3398</a>, <a href="https://github.com/xerj-org/xerj/pull/3454">#3454</a></td>
      <td>Merged</td>
    </tr>
    <tr>
      <td>Search relevance scoring fix</td>
      <td><a href="https://github.com/xerj-org/xerj/pull/2553">#2553</a></td>
      <td>Merged</td>
    </tr>
    <tr>
      <td>Indexing reliability: crash, hang, and data-loss fixes</td>
      <td><a href="https://github.com/xerj-org/xerj/pull/2723">#2723</a>, <a href="https://github.com/xerj-org/xerj/pull/2816">#2816</a>, <a href="https://github.com/xerj-org/xerj/pull/2860">#2860</a>, <a href="https://github.com/xerj-org/xerj/pull/2863">#2863</a></td>
      <td>Merged</td>
    </tr>
    <tr>
      <td>Agent Skill indexing and session-memory imports</td>
      <td><a href="https://github.com/xerj-org/xerj/pull/2741">#2741</a>, <a href="https://github.com/xerj-org/xerj/pull/2748">#2748</a>, <a href="https://github.com/xerj-org/xerj/pull/2802">#2802</a>, <a href="https://github.com/xerj-org/xerj/pull/2883">#2883</a>, <a href="https://github.com/xerj-org/xerj/pull/2894">#2894</a></td>
      <td>Merged</td>
    </tr>
    <tr>
      <td>Further Elasticsearch API and query fixes</td>
      <td><a href="https://github.com/xerj-org/xerj/pull/3795">#3795</a>, <a href="https://github.com/xerj-org/xerj/pull/3796">#3796</a></td>
      <td>In&nbsp;review</td>
    </tr>
  </tbody>
</table>

### [pydantic](https://github.com/pydantic/pydantic)

Data validation library for Python.

<table>
  <thead>
    <tr>
      <th align="left" width="370">Contribution</th>
      <th align="left" width="380">Pull requests</th>
      <th align="left" width="96">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>JSON Schema documentation accuracy fix</td>
      <td><a href="https://github.com/pydantic/pydantic/pull/14276">#14276</a></td>
      <td>Merged</td>
    </tr>
    <tr>
      <td>Import path validation crash fix</td>
      <td><a href="https://github.com/pydantic/pydantic/pull/14374">#14374</a></td>
      <td>In&nbsp;review</td>
    </tr>
  </tbody>
</table>

## Tech stack

- **Languages:** Python, TypeScript, SQL, Java, Rust, Bash and Korn shell
- **Databases and data:** Oracle, Microsoft SQL Server, PostgreSQL, Snowflake, SQLite, pandas, NumPy
- **AI engineering:** Claude Code, MCP servers, Agent Skills, LLM evaluation and tracing (Langfuse)
- **Web and apps:** Next.js, React, React Native (Expo), three.js, FastAPI, Spring
- **Cloud and delivery:** AWS, Vercel, Supabase, Docker, GitHub Actions, Sentry
- **Testing and quality:** pytest, Vitest, Playwright, mypy (strict)
- **Enterprise systems:** PowerFAIDS, PeopleSoft, Workday, Slate, AppWorx job scheduling

## Experience and education

- **Programmer Analyst, Financial Systems**, DeVry University (2026 to present)
- **Full Stack Software Engineer (contract)**, Ice Sense Hockey, LLC (2026)
- **Systems Specialist, Financial Aid**, College of the Holy Cross (2024 to 2026)
- **B.S. Computer Science and B.S. Business Administration (Finance)**, Worcester State University
- **IEEE publication (CSCI 2023):** undergraduate research on data sonification, with the [AudioFY](https://github.com/jelbirt/AudioFY-Data) app behind it
