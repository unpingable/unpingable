# The Unpingable Project

**Independent research and software development in systems, formal methods, and governed computation.**

Unpingable is the independent research and development project of [James Beck](https://github.com/beckness).

What happens when software produces the right result for the wrong reason? When a process is replaced, a credential is revoked, an operation loses its acknowledgement, or the evidence supporting a decision turns out to be wrong?

Unpingable explores these problems through operating systems, machine-checked proofs, operational infrastructure, and working software. The common thread is building systems that preserve the distinction between **what is possible, what is authorized, what happened, and what remains owed.**

[Project website](https://unpingable.com/) · [Papers and working notes](https://github.com/unpingable/papers) · [Lean research release (DOI)](https://doi.org/10.5281/zenodo.20369489)

**Start here** · [ABSD developer preview and quickstart](https://github.com/unpingable/absd/blob/main/QUICKSTART.md) · [Constellation recovery demonstration](https://unpingable.com/constellation/#demo) · [Plain-language introduction to the Lean models](https://github.com/unpingable/lean/blob/main/docs/PLAIN-LANGUAGE-SUMMARY.md)

## Systems and research

| Project | What it does |
| :--- | :--- |
| **[ABSD](https://github.com/unpingable/absd)** | An experimental operating system in Rust. Explores resource authority, effect acceptance, and legitimate continuation across failure and replacement. [Developer preview source and quickstart](https://github.com/unpingable/absd/blob/main/QUICKSTART.md). |
| **[Constellation](https://unpingable.com/constellation/)** | Infrastructure observation and governed automation. Separates diagnosis, permission, execution custody, and verification so a worker's report of success does not become proof of success. [Component map and demonstrations](https://github.com/unpingable/unpingable-site). |
| **[Lean&nbsp;4](https://github.com/unpingable/lean)** | Formal models of governed computation and machine-checked counterexamples concerning evidence, authority, custody, and obligation. [Plain-language introduction](https://github.com/unpingable/lean/blob/main/docs/PLAIN-LANGUAGE-SUMMARY.md) · [What the proofs establish](https://github.com/unpingable/lean/blob/main/WHAT-THIS-PROVES.md). |
| **[Δt Framework](https://github.com/unpingable/papers)** | Papers and exploratory work on systemic failure, temporal mismatch, authority, and recovery. Selected claims are audited against the companion Lean formalizations. |

## Instruments and applications

| Project | Try or explore |
| :--- | :--- |
| **[Labelwatch](https://github.com/unpingable/atproto-labelwatch)** | An observatory for the AT Protocol labeling ecosystem. Explore [known labelers](https://labelwatch.neutral.zone/labelers) and recent public label observations. |
| **[Weatherwatch](https://github.com/unpingable/atproto-weatherwatch)** | [Live aggregate network activity](https://weatherwatch.neutral.zone/) on ATProto, with explicit observation coverage and no individual profiling. |
| **[Synesthesia](https://github.com/unpingable/synesthesia)** | A terminal-native visual instrument that turns machine activity into weather. [Demo and Linux release](https://github.com/unpingable/synesthesia). |
| **[Marginalia](https://github.com/unpingable/marginalia)** | An experimental AI-assisted writing room for long-form fiction. Persistent conversations, branching exploration, and explicit control over what becomes canon. |

## How the work is done

Start with a question. State the assumptions. Build a specimen that can fail. Preserve the results, including the ones that contradict the original idea.

This is an independent, developer-directed project. AI coding agents are used extensively in implementation and review. Automated review is not independent human scrutiny; formal results establish properties of their stated models, and runtime claims require their own evidence. Projects range from exploratory research to running public services. Each repository describes its own status and limitations.

Technical criticism, counterexamples, replication attempts, and questions are welcome. Open an issue in the relevant repository or start with the [project website](https://unpingable.com/).
