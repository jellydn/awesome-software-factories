# Awesome Software Factories
<!-- ALL-CONTRIBUTORS-BADGE:START - Do not remove or modify this section -->
[![All Contributors](https://img.shields.io/badge/all_contributors-2-orange.svg?style=flat-square)](#contributors-)
<!-- ALL-CONTRIBUTORS-BADGE:END -->

A curated list of **AI-powered software factories**: systems that automate multiple stages of the software delivery lifecycle, from intake and planning through implementation, verification, review, and feedback.

> **Scope:** Software factories, not general-purpose coding assistants, agent frameworks, or isolated multi-agent orchestration tools.

## Contents
- [Software factories](#software-factories)
- [Factory-building platforms](#factory-building-platforms)
- [Factory-supporting components](#factory-supporting-components)
- [Open standards & specifications](#open-standards--specifications)
- [Learning resources](#learning-resources)
- [Lessons from practice](#lessons-from-practice)
- [Contributing](#contributing)

## Software factories

Projects are listed for their **factory workflows**, not merely their ability to generate code.

- [Mastra Factory](https://mastra.ai/factory) ([release notes](https://mastra.ai/blog/announcing-new-capabilities-in-mastra-factory)) — Open-source configurable issue-to-PR factory with intake, triage, planning, sandboxed implementation, review, live previews and manual or automatic stage transitions; pre-1.0.

- [Warp](https://www.warp.dev/) — Cloud software factory with triage, planning, implementation, review and self-improvement workflows. [Factory Blueprints](https://www.warp.dev/blog/factory-blueprints-a-new-format-for-defining-software-factories-as-code) (Dec 2, 2026) adds declarative stages, conditional transitions, configurable workers and human gates. See [Warp's factory talk](https://www.youtube.com/watch?v=htM02KMNZnk&t=17730s).
- [8090 Software Factory](https://www.8090.ai/) ([docs](https://docs.8090.ai/), [changelog](https://docs.8090.ai/resources/changelog)) — Requirements → blueprints → work orders → coding-agent execution and linked PRs, with feedback and traceability. November 10–16 updates added usage-cost administration, MCP connector controls, PR-linked agent chats, and configurable work-order statuses; implementation and merge still involve external coding agents and human review.
- [OpenAI Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/) — Issue-driven orchestration for autonomous software work.

- [ProPR](https://propr.dev/) ([GitHub](https://github.com/integry/propr)) — Apache-2.0 self-hosted factory that turns labeled GitHub issues into PRs using isolated Docker containers and Git worktrees, with optional planning and automated review-and-fix loops before human merge.
- [Tessl](https://tessl.io/) ([changelog](https://docs.tessl.io/changelog-web)) — GitHub issue-triggered factory with agent implementation, PR delivery, workflow loops and quality/cost metrics; humans review and merge (factory launch documented November 6, 2026).
- [Factory](https://factory.com/product/software-factory) — Droids turn tickets into PRs and can run automated code review and QA. In [Missions](https://docs.factory.com/missions/overview), a human approves the plan before execution and separate agents validate each milestone. See [Automations](https://docs.factory.com/automations/overview) for the ticket-to-PR and review workflows.
- [Amp](https://ampcode.com/) — [Linear issues](https://ampcode.com/docs/integrations/linear) can start agents in isolated environments for triage or implementation. [GitHub subscriptions](https://ampcode.com/docs/integrations/github) return CI and review updates to the agent, and [Spaces](https://ampcode.com/docs/spaces) lets teammates steer parallel work and review results before shipping.

## Factory-building platforms

These are useful for constructing factory workflows, but should not be confused with complete autonomous software factories.

- [Kody](https://kody.codes/) ([source](https://github.com/kentcdodds/kody), [factory map](https://kody.codes/docs/kody-factory)) — Kent C. Dodds' shared cloud for AI agents: durable memory, reusable TypeScript packages, secrets, integrations, and scheduled/webhook-triggered jobs. A foundation for building software factory workflows, **not** an autonomous coding agent itself.

## Factory-supporting components

Tools with a documented integration interface for a specific factory lifecycle stage. These are not software factories or agent orchestrators.

### Intake and triage

- [Triaghe](https://github.com/jdx/triaghe) — Self-hosted GitHub inbox with tested, deterministic rules for filtering bot activity, surfacing human review requests and failed checks, and identifying merge-ready PRs. Its read-only JSON API for service tokens can supply intake signals to factory workflows; human acknowledgment remains explicit. Runs on Cloudflare Workers and D1. Does not implement or orchestrate coding agents.

### Context and memory between stages

- [ClickHouse Loom](https://github.com/ClickHouse/loom) ([software factory docs](https://loom.clickhouse.com/docs/use-cases/multi-agent)): Apache-2.0 self-hosted server that keeps shared memory, a code index and run history between the implementation and review stages. Agents reach it over MCP, HTTP, or the Python and TypeScript SDKs, each with a token scoped to a namespace, and a lesson linked to a function or file comes back flagged once a later indexed commit changes that code. It does not run agents, tests or approvals; the orchestrator, CI and human review stay in charge of those gates.

## Open standards & specifications

Specifications for defining software factories, separate from the runtimes that execute them.

- [Open Factory Spec (OFS)](https://github.com/warpdotdev/open-factory-spec) — An open, declarative specification from Warp for defining software factories as code, including workflows, workers, execution environments, governance and benchmarks. An emerging MIT-licensed specification, not a factory runtime. See the [December 10 announcement](https://www.warp.dev/blog/introducing-the-open-factory-spec-an-open-specification-for-software-factories).

## Learning resources

Focused articles, talks, and walkthroughs about **end-to-end software factories** (not generic AI coding tutorials).

### Articles and technical write-ups

- [From One Agent to a Software Factory: Scaling AI Coding Agents across Your Org (Dec 23, 2026)](https://www.infoq.com/news/2026/12/databricks-software-factory/) — InfoQ report on Databricks' QCon talk: ticket-based coordination, role-specific agents, sandbox permissions, risk-based human approvals, automated bug-to-PR workflows and end-to-end checks.

- [How to build a software factory that self-improves — Ben Holmes (Dec 9, 2026)](https://www.warp.dev/blog/build-self-improving-software-factory) — Cost per merged PR, rubric-based run scoring, scheduled failure analysis and human-reviewed configuration improvement PRs; vendor implementation guide.
- [Why dim software factories are the way forward — Tariq Shaukat (Dec 11, 2026)](https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/) — Risk-based human gates, deterministic checks protected from coding agents, and audit trails; Sonar-sponsored content, not independent editorial research.

- [Factory Blueprints: a new format for defining software factories as code (Dec 2, 2026)](https://www.warp.dev/blog/factory-blueprints-a-new-format-for-defining-software-factories-as-code) — Warp's declarative workflow graph, separating stage transitions and human gates from worker models, tools and environments; vendor documentation.

- [How OpenAI’s Performance Factory keeps ChatGPT fast (Nov 19, 2026)](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/) — Production case study: alert-driven diagnosis, adversarial review, proposed fixes, human deployment approval, and post-deployment recovery verification using durable task state.
- [Software factories and code reviews with Harjot Gill (Nov 18, 2026)](https://newsletter.pragmaticengineer.com/p/software-factories-and-code-reviews) — Pragmatic Engineer interview on agent-driven delivery, verification loops, release risk and AI spending; practitioner perspective.

- [Running a Software Factory Efficiently at Uber Scale — Uday Kiran Medisetty (Aug 27, 2026)](https://www.uber.com/us/en/blog/efficient-software-factory/) — Engineering case study on agent-driven SDLC adoption, skill execution at scale, and AI cost observability; operational lessons rather than a standalone factory product.

- [7 core components for building a software factory — Ben Holmes (Warp)](https://www.warp.dev/blog/7-ways-to-build-a-software-factory) — Vendor-authored architecture checklist: factories as code, shared history, benchmarks, factory chat, artifacts, computer-use verification, and agent action traces.

- [Don't vibe code your software factory — Zach Lloyd (Nov 4, 2026)](https://www.warp.dev/blog/build-production-software-factory) — Factory-as-code, durable orchestration, recorded artifacts, replayable benchmarks, and integrations with existing work tools. **Vendor perspective**.
- [Instant Software Factories — Wenxin Jiang and Mikola Lysenko (Oct 26, 2026)](https://arxiv.org/abs/2610.36254) — Research proposal for cron-driven agent swarms coordinated through GitHub; reports early observations and explicitly notes its bootstrap method is not yet evaluated.
- [Software factory blueprints — Ben Holmes](https://x.com/bholmesdev/status/2118048032336019545) — Typed triage → spec → implement → review pipelines, conditional routing, human-decision gates, and A/B-testable workflows (commentary on Zach Lloyd's article).

- [The Kody factory map](https://kody.codes/docs/kody-factory) — Official guide to Kody's reusable execution, credentials, integrations, and factory primitives.

- [OpenAI: Open-source Codex orchestration — Symphony](https://openai.com/index/open-source-codex-orchestration-symphony/) — Issue-to-implementation orchestration architecture.
- [Building your own software factory — AIE Talks](https://aietalks.com/talks/building-your-own-software-factory) — Structured code, guardrails, environments, feedback loops, and agent autonomy.
- [Software Factories at AI Engineer World's Fair 2026 — annotated talk notes](https://github.com/sidneyhori/aiewf-2026/blob/main/01-talks/software-factories-stream.md) — Links and summaries of software factory talks.

### Talks & Interviews

- [Software factories, the future of engineering, and mindset — Matt Palmer with Lauren Tan (@poteto)](https://www.youtube.com/watch?v=7_kbBlaCQ9k) — Live discussion of software factories, the "poteto pyramid" of trust, feedback loops, taste, and cloud agents.
- [Trust coding agents with formal verification (Dec 3, 2026)](https://www.warp.dev/events/trust-coding-agents-with-formal-verification) — [Recording (Dec 4)](https://www.youtube.com/watch?v=V549brOY5ow) — Warp demonstrations of property-based testing with fast-check, model checking with TLA+, and proof-backed code with Bend and Lean; property tests are not mathematical proofs.
- [AI Architect Reveals How Software Factories Actually Work — Florian Buetow (Nov 25, 2026)](https://metacast.app/podcast/beyond-coding/1Lw9eqpv/ai-architect-reveals-how-software-factories-actually-work/VB4Ke3we) — Beyond Coding episode on pipeline stages, governance, tracing, evaluations, stress testing and human approval gates.
- [Building the Agentic Software Factory — Matan Grinberg and Thomas Dohmke (World Congress 2026)](https://www.wearedevelopers.com/events/world-congress-2026-north-america/sessions/1844-building-the-agentic) — Recorded discussion of agent-first software delivery, Git hosting, and review workflows (September 24; previously unlisted).
- [Building your own software factory — Eric Zakariasson](https://www.youtube.com/watch?v=rnDm57Py54A) — Practical requirements for agent-driven development.
- [What it actually takes to build a software factory — Tereza Tížková](https://www.youtube.com/watch?v=vGCJ7diEtrw) — The autonomous software lifecycle.
- [Building self-improving agent software factories — Suraj Gupta (Warp)](https://www.youtube.com/watch?v=TN3mj92oZ8I) — Skills, memory, model routing, and feedback.
- [How to build a software factory with AI agents — David Ondrej](https://www.youtube.com/watch?v=ZHOmBeMNbnc) — Hands-on factory orchestration.
- [Building a Software Factory that actually works — Greg Isenberg / Ras Mic](https://www.youtube.com/watch?v=_LCeJZFIsd4) — Isolate, build, prove, ship.
- [No Token Budget: Agentic Software Factories on Kubernetes — Carl Ross](https://youtu.be/2QK1rOmO7Vk) — Isolated runtimes, control planes, autonomous CI/CD.
- [AI Engineer World's Fair 2026: Software Factories track](https://www.youtube.com/watch?v=htM02KMNZnk) — Conference talks, including Warp's self-improving factory.

### Engineering Principles

- [All Code Is Slop (Except Mine) — Lauren Tan (AI Engineer)](https://www.youtube.com/watch?v=O_zcc6Xl12g) — How the Grok Bot team at SpaceXSI shipped 11,000 PRs in a month with about a 0.5% revert rate, using enforceable architecture, lint rules, runtime checks, and TLA+/Lean verification.

### Reference Implementations

- [Warp Factory Examples](https://github.com/warpdotdev/warp-factory-examples) — Reference factory definitions as code for Warp Factories, from a single review automation to a multi-stage issue-to-PR workflow; copy one into your repository and adapt it.

### Verification & Testing

Tools a factory can use as validation gates.

- [Bombadil](https://github.com/antithesishq/bombadil) — Antithesis' property-based testing for web and terminal UIs; explores the UI autonomously and checks correctness properties locally, in CI, or inside Antithesis.
- [Anneal](https://github.com/google/anneal) — Google's formal verifier for Rust in Lean 4; checks a program against its specification and proof and reports what is proven, assumed, and wrong (alpha quality).

## Lessons from practice

Real results from adding verification to agent-maintained repositories.

- **Executable conventions find bugs.** Turning AGENTS.md rules into a convention-check script found a bug in [jellydn/my-ai-tools](https://github.com/jellydn/my-ai-tools): `cli.sh --dry-run` deleted installed Cline skills, because an `rm -rf` ran outside the dry-run wrapper.
- **Silent checks rot.** A typecheck passed silently for months because its script looked for a `tsc` path that TypeScript 7 does not ship.
- **Property tests catch shipped bugs.** proptest on [jellydn/logpilot](https://github.com/jellydn/logpilot) found 3 real bugs in shipped parser code: a panic on multi-byte whitespace, `Unknown` severity sorting above `Fatal`, and a regex overriding a structured JSON level.
- **Formal proof costs a lot.** An Anneal proof of a 21-line selection rule in folderlens needed about 751 Lean lines (about 36:1) and runs only on Linux. For small finite inputs, an exhaustive test is already a full proof.
- **Fix the pipeline before adding tests.** Running post-land scenario steps in a pool of 2 saved about 850 s. Making silent test skips fail is worth more than adding new tests.

## Inclusion criteria

A listed **software factory** should demonstrate several connected SDLC stages, repeatable autonomous workflows, validation gates, and a clear execution model. Projects that only offer chat, code completion, agent spawning, or generic orchestration do not qualify on their own.

Factory-building platforms, narrowly scoped supporting components, and open specifications are labeled separately. Supporting components must cover a specific factory lifecycle stage and expose a documented integration interface; they do not qualify as factories themselves. Resources must directly address software factory design, operation, or real-world implementations.

## Contributing

Contributions and corrections are welcome via pull requests. Include an official project link, a short factual description, and evidence of the factory workflow. Avoid affiliate links and unverified claims.

## License

[MIT](LICENSE).

## Contributors ✨

Thanks goes to these wonderful people ([emoji key](https://allcontributors.org/en/reference/emoji-key/)):

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://productsway.com/"><img src="https://avatars.githubusercontent.com/u/870029?v=4&size=100" width="100px" height="100px" alt="Dung Duc Huynh (Kaka)"/><br /><sub><b>Dung Duc Huynh (Kaka)</b></sub></a><br /><a href="https://github.com/jellydn/awesome-software-factories/commits?author=jellydn" title="Documentation">📖</a></td>
      <td align="center" valign="top" width="14.28%"><a href="https://propr.dev"><img src="https://avatars.githubusercontent.com/u/829273?v=4&size=100" width="100px" height="100px" alt="Rinalds Uzkalns"/><br /><sub><b>Rinalds Uzkalns</b></sub></a><br /><a href="https://github.com/jellydn/awesome-software-factories/commits?author=integry" title="Documentation">📖</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!