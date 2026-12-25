<p align="center"><a href="#the-build-log"><img src="hero.svg" width="100%" alt="The Inference Line: an animated metro map tracing a token through an LLM, including tokenization, transformer layers, KV cache and decoding. Anurag Gupta, B.Sc. CS 2028, Mumbai." /></a></p>

<p align="center"><a href="#the-build-log"><b>BUILD LOG</b></a> &nbsp;·&nbsp; <a href="#next-departure"><b>NEXT DEPARTURE</b></a> &nbsp;·&nbsp; <a href="#past-open-source-work"><b>OPEN SOURCE</b></a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/anuragguptamlse/">LINKEDIN</a></p>

I'm a B.Sc. Computer Science student at Ramnarain Ruia Autonomous College, Mumbai (2025–2028). My interests are the layers beneath an ML model: numerical computation, memory, algorithms and backend services.

The animated map above is a simplified illustration of how an autoregressive language model generates text, inspired by the interconnected routes of a metro network. It is not a benchmark or an implementation claim.

## The build log

> **01 · Application layer** &nbsp; | &nbsp; [**FixTrace** ↗](https://github.com/anurag-mds/FixTrace)
>
> Python · TypeScript · WebMCP · Local inference
>
> AI-assisted prototype for civic issue tracking, with browser-native WebMCP tools, role-based access and repair verification workflows.

> **02 · Service layer** &nbsp; | &nbsp; [**Employee Attendance System** ↗](https://github.com/anurag-mds/employee_attendance_system)
>
> Java · MySQL · Tomcat
>
> Academic team project. My work focused on authentication, integration, testing and documentation, with AI assistance.

## Next departure

**TraceML — planned learning project, not yet implemented.**

A small CPU-first inference service built to explore where request latency and memory usage actually come from. I intend to build it from first principles and measure it as I go.

```text
HTTP request → bounded queue → batch scheduler → small MLP → response
                    │               │                │
                 wait time       batch size      matrix math
                    └─────────── traces ─────────────┘
```

<details>
<summary>Expand the learning objectives</summary>

- Implement matrix multiplication in Python and C; understand memory layout and allocation.
- Compare immediate, fixed and adaptive batching using reproducible experiments.
- Instrument latency, queue time and memory use, then explain the trade-offs.
- Write tests, document the evidence and distinguish measurements from hypotheses.

</details>

## Past open-source work

Merged pull requests from March 2026:

| Repository | Contribution |
| :--- | :--- |
| Turing.jl | [#2779](https://github.com/TuringLang/Turing.jl/pull/2779), local random number generators in tests |
| DynamicPPL.jl | [#1311](https://github.com/TuringLang/DynamicPPL.jl/pull/1311), automatic differentiation interface changes |
| DataFrames.jl | [#3526](https://github.com/JuliaData/DataFrames.jl/pull/3526), corrected error-message guidance |

---

<p align="center"><a href="https://www.linkedin.com/in/anuragguptamlse/">LinkedIn</a> &nbsp;·&nbsp; <a href="mailto:anurag.dsgupta@gmail.com">Email</a></p>
