<div align="center">
  <img src="assets/header.svg" alt="AnimusLab — independent research and engineering" width="100%">
  <br><br>
  <p><strong>Founded by Tanishq Dasari</strong> · Independent builder · AI governance</p>
  <p><em>Building systems that make automated actions accountable.</em></p>

  <a href="https://animuslab.dev"><img src="assets/link-website.svg" alt="Website: animuslab.dev"></a>
  <a href="https://github.com/Tanishq1030"><img src="assets/link-github.svg" alt="GitHub: Tanishq1030"></a>
  <a href="https://www.linkedin.com/in/tanishq-dasari-15697231a/"><img src="assets/link-linkedin.svg" alt="LinkedIn: Connect"></a>
  <a href="mailto:tan@animuslab.dev"><img src="assets/link-email.svg" alt="Email: Get in touch"></a>
  <a href="https://pypi.org/project/anchor-audit/"><img src="assets/link-anchor.svg" alt="Anchor on PyPI, version 6.2.2"></a>
</div>

---

## Research direction

AnimusLab develops open-source infrastructure for governing AI agents and automated decision systems, with an initial focus on regulated and financial environments.

The central question is:

> **Was this action authorized — and can we prove what happened?**

Our work explores three layers of the action lifecycle:

- **Before execution** — inspect code and configuration for policy violations.
- **At runtime** — enforce controls at the points where actions are taken.
- **After execution** — preserve a tamper-evident record of decisions and events.

AnimusLab is an independent, bootstrapped research and engineering effort. The goal is to build technically useful infrastructure, document its limitations, and make its behavior open to independent examination.

## Selected work

| Project | Focus |
|---|---|
| **[Anchor](https://github.com/AnimusLab/Anchor)** | Open-source governance engine for AI agents: static checks, runtime guards, enforcement decorators, and a hash-chained decision audit log. Python + Rust. |
| **[Anchor Hub](https://github.com/AnimusLab/anchor-web)** | Licensed control-plane project for Anchor teams, in development. |
| **[Canon](https://github.com/AnimusLab/Canon)** | Tamper-evident synchronization, diffing, and auditing of external regulatory and policy sources. |
| **[H.O.R.U.S.](https://github.com/AnimusLab/H.O.R.U.S)** | Local-first console for public geospatial and telemetry signals. |
| **[FORGE](https://github.com/AnimusLab/FORGE)** | Rust engine designed to turn free cloud storage into a queryable database. |
| **[AnchorGrid-hub](https://github.com/AnimusLab/AnchorGrid-hub)** | Agent-network experiment built around Anchor's integrity checks. |
| **[Shadow Watch](https://github.com/AnimusLab/Shadow_Watch)** | Behavioral intelligence library for activity profiles and account-takeover detection. |
| **[QuantForge Terminal](https://github.com/AnimusLab/QuantForge-terminal)** | Developer-focused financial terminal with AI analytics and CLI tooling. |

### Start with Anchor

```bash
pip install anchor-audit
```

[Source code](https://github.com/AnimusLab/Anchor) · [PyPI](https://pypi.org/project/anchor-audit/) · [Implementation status](https://github.com/AnimusLab/Anchor/blob/main/docs/IMPLEMENTATION_STATUS.md)

Anchor's implementation status distinguishes declared rules from rules that currently have working detectors. Its output is not a compliance certification.

## Research & publications

- **The $3 Billion Warning: Governance Failures in Automated Finance and the Deterministic Infrastructure Response** — SSRN, 2026. [Read the paper](https://papers.ssrn.com/abstract=6933558)
- **Anchor: A Federated Governance Engine for Secure and Compliant Agentic AI Systems** — preprint describing Anchor v4.3.5. [DOI record](https://doi.org/10.5281/zenodo.19734724)
- **Case studies and governance archive** — [AnimusLab case studies](https://github.com/AnimusLab/animuslab-case-studies)
- **ORCID** — [0009-0008-1597-1834](https://orcid.org/0009-0008-1597-1834)

## Open-source community

Contributor to [FINOS Labs](https://www.finos.org/). A contribution to the DTCC Hackathon 2026 was merged, adding automated mapping from architectural components to governance mitigations in the FINOS reference architecture.

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,rust,ts,js,nextjs,fastapi,postgres,docker,git,github,linux&theme=dark" alt="Python, Rust, TypeScript, JavaScript, Next.js, FastAPI, PostgreSQL, Docker, Git, GitHub and Linux">
</p>

<div align="center">
  <sub>Build carefully. Document honestly. Improve in public.</sub>
</div>
