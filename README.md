<div align="center">

# Aditya Yadav

**Building Atrium — ten reasoning instruments, each with its own backend, database and frontend.**

[![Atrium](https://img.shields.io/badge/portal-atrium-6e40c9?logo=astro&logoColor=white)](https://github.com/zenithal-410/atrium)
[![Portfolio](https://img.shields.io/badge/portfolio-zenithal--410.github.io-1f6feb?logo=githubpages&logoColor=white)](https://zenithal-410.github.io/)
[![Primary account](https://img.shields.io/badge/primary-zenithal--409-181717?logo=github&logoColor=white)](https://github.com/zenithal-409)

</div>

---

This is my second account: a lab for small, focused reasoning tools. Each app
does one thing, keeps its own data, and can run on its own. **Atrium** is only a
front door — it builds each frontend, serves the static result, and adds one
shared navigation tab. No merged databases, no shared state.

Full-stack developer in Kolkata, India. Python, TypeScript and JavaScript, with
FastAPI, Astro and SQLite doing most of the work.

## The ten rooms

| # | Room | What it does | Repository | API | Live |
| --- | --- | --- | --- | --- | --- |
| 01 | **Socratic Debate Partner** | Argues any position Socratically — claim profiles, reasoning graphs, follow-up pressure. | [repo](https://github.com/zenithal-410/socratic-debate-partner) | `8001` | [open](https://zenithal-410.github.io/socratic-debate-partner/) |
| 02 | **Bias Mirror** | Detects cognitive biases in text — bias maps, explorer, detection timeline. | [repo](https://github.com/zenithal-410/cognitive-bias-detector) | `8002` | [open](https://zenithal-410.github.io/cognitive-bias-detector/) |
| 03 | **ContraLens** | Surfaces contradictions across a corpus — claim extraction with evidence spans, ranked conflict pairs. | [repo](https://github.com/zenithal-410/contradiction-finder) | `8003` | [open](https://zenithal-410.github.io/contradiction-finder/) |
| 04 | **Unknown Engine** | Maps the boundary between known and unknown — gap maps and open-question analysis per field. | [repo](https://github.com/zenithal-410/unknown-research-engine) | `8004` | [open](https://zenithal-410.github.io/unknown-research-engine/) |
| 05 | **AI Showrunner** | Runs a serialized fiction room — living story bible, continuity tracking, episode drafting. | [repo](https://github.com/zenithal-410/ai-showrunner) | `8005` | [open](https://zenithal-410.github.io/ai-showrunner/) |
| 06 | **Counterfactual History** | Explores alternate history branches from real divergence points, side by side. | [repo](https://github.com/zenithal-410/counterfactual-history) | `8006` | [open](https://zenithal-410.github.io/counterfactual-history/) |
| 07 | **Architecture Archaeologist** | Digs through a codebase — ingestion, dependency maps, Q&A and archaeology reports. | [repo](https://github.com/zenithal-410/architecture-archaeologist) | `8007` | [open](https://zenithal-410.github.io/architecture-archaeologist/) |
| 08 | **Code Optimizer** | Proposes measured optimizations — impact estimates, diff preview, applied history. | [repo](https://github.com/zenithal-410/code-optimizer) | `8008` | [open](https://zenithal-410.github.io/code-optimizer/) |
| 09 | **Policy Simulator** | Simulates and compares policy outcomes across affected groups. | [repo](https://github.com/zenithal-410/policy-simulator) | `8009` | [open](https://zenithal-410.github.io/policy-simulator/) |
| 10 | **Premortem Engine** | Runs premortem analyses on plans — failure scenarios, ranked risks, tracked mitigations. | [repo](https://github.com/zenithal-410/premortem-engine) | `8010` | [open](https://zenithal-410.github.io/premortem-engine/) |

## How the suite fits together

```mermaid
flowchart TD
  U[Visitor] --> P[Atrium portal]
  P --> S1[Room 01 frontend]
  P --> S2[Room 02 frontend]
  P --> S3[... ten static frontends]
  S1 -->|REST| B1[FastAPI :8001]
  S2 -->|REST| B2[FastAPI :8002]
  S3 -->|REST| B3[FastAPI :8003-8010]
  B1 --> D1[(SQLite)]
  B2 --> D2[(SQLite)]
  B3 --> D3[(SQLite)]
```

- **One app, one repo.** Every room builds with its own Astro config and deploys
  its frontend to GitHub Pages.
- **One app, one backend.** Each FastAPI process runs on its own port and owns
  its own SQLite file and search index.
- **Atrium owns nothing.** The portal reads only each app's name, tagline,
  routes, port and page count from a build-time manifest.
- **Static by default.** The frontends work as static sites; the backends are
  only needed for live analysis.

## Also on this account

- **[zenithal-410.github.io](https://github.com/zenithal-410/zenithal-410.github.io)** — the portfolio for this account.
- **[human-skills](https://github.com/zenithal-410/human-skills)** — a registry of human skills.

## GitHub stats

<div align="center">

[![Stats](https://github-readme-stats.vercel.app/api?username=zenithal-410&show_icons=true&hide_border=true&theme=transparent&include_all_commits=true&count_private=true)](https://github.com/zenithal-410)
[![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=zenithal-410&layout=compact&hide_border=true&theme=transparent&langs_count=8)](https://github.com/zenithal-410?tab=repositories)

</div>

## Main account

The knowledge atlases, field guides and research labs live on
**[zenithal-409](https://github.com/zenithal-409)** — including
[idea-atlas](https://github.com/zenithal-409/idea-atlas),
[open-discovery-lab](https://github.com/zenithal-409/open-discovery-lab) and
[openstock](https://github.com/zenithal-409/openstock).

---

<div align="center">
<sub>Ten instruments. One front door. No shared data.</sub>
</div>
