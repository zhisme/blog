---
title: "CV"
layout: cv
type: cv

name: "Evgeny Zhdanov"
headline: "AI / LLM Engineer · Senior Ruby on Rails Developer"
email: "evdev34@gmail.com"
photo: "/cv/profile.jpg"
location: "Remote · GMT+3"
filename: "Zhdanov_Evgeny_AI_LLM_Engineer"

summary_short: "AI / LLM engineer and senior backend developer: LLM orchestration and AI code review at OpenTalon / Talooner (Go, MCP, AI security), senior Rails at Tokentech with LLM-assisted development. English C1, remote."

links:
  - name: "Blog"
    url: "https://zhisme.com"
  - name: "LinkedIn"
    url: "https://www.linkedin.com/in/zhisme/"
  - name: "Telegram"
    url: "https://t.me/zhisme_dev"
  - name: "GitHub"
    url: "https://github.com/zhisme"
---

## Summary

Ten years of backend engineering, with the last two years focused on LLM infrastructure alongside full-time Ruby on Rails work. I build the layer between model APIs and production systems: multi-provider routing, evaluation, prompt injection prevention, MCP tool integration and LLM-assisted engineering workflows. I founded and maintain OpenTalon, an open source LLM orchestration platform in Go, and Talooner, a commercial AI code review built on it. I also work as a Senior Ruby on Rails Developer at Tokentech, where I use LLM-assisted development for legacy Rails modernization, test generation and code review.

English C1, five years in international remote teams.

## Core competencies

**LLM architecture** — multi-provider routing (OpenAI / Anthropic Claude / DeepSeek), deterministic pre/post-processing, agent topologies, MCP tool integration, on-prem and single-tenant deployment, provider evaluation on real workloads.

**AI security** — prompt injection prevention, sandboxed tool execution, plugin isolation as separate OS processes, scoped access for enterprise chat channels (Teams / Slack), OWASP LLM Top 10.

**LLM-assisted engineering** — prompt and context design for large codebases, AI code review workflows, generated tests, verification of model output, LLM assistants in daily Ruby/Rails development.

**Production backend** — Go and Ruby/Rails services, gRPC/Protobuf, PostgreSQL / MySQL, RabbitMQ (AMQP), Sidekiq / Solid Queue, Kubernetes / OpenShift, Helm, Argo CD, GitHub Actions / GitLab CI, Prometheus / Grafana, PCI DSS / OWASP remediation.

**Collaboration** — customer-facing discovery and onboarding, rules and policy design with domain experts, technical writing (zhisme.com, 10+ articles), team lead of five.

## Experience

### Founder & AI Engineer (Part-time) — OpenTalon / Talooner

May 2025 – Present · Remote · github.com/opentalon

Go, gRPC, Protobuf, LLM APIs (OpenAI, Anthropic Claude, DeepSeek), MCP, AI agents, Datalog/Datalevin, PostgreSQL, Kubernetes, Helm, GitHub Actions, GitLab CI, Prometheus, Grafana.

**OpenTalon — enterprise LLM orchestration platform (github.com/opentalon)**

- Provider-agnostic routing across OpenAI, Anthropic Claude and DeepSeek: model chosen per task on quality, latency and cost, with fallback and one interface — token economics without vendor lock-in.
- Built the evaluation path that makes routing decisions defensible: same workload replayed across providers, compared on output quality, p95 latency and cost per task rather than vendor benchmarks.
- Prompt injection prevention: every request passes a security check before the model call, guard plugins sanitize tool results before the model sees them — closes the main OWASP LLM Top 10 risk, and one compromised integration cannot poison the context or reach other plugins.
- Architecture principle "the LLM writes code, the runtime keeps it safe" (after Cloudflare Code Mode for MCP): the model emits scenarios in a restricted DSL whose grammar cannot express an unsafe operation — a structural sandbox instead of a policy we hope the model follows.
- Plugin isolation: each plugin is a separate OS process behind gRPC + Protobuf; channel-aware authentication for enterprise messengers (Teams / Slack); MCP as the fact source for agents plus a host scheduler for recurring jobs.

**Talooner — AI code review for agent-assisted development (talooner.com)**

- Delivered end-to-end to two companies: discovery, policy design on top of their own guides and ownership rules, rule tests, CI workflow, pilot on real pull requests. Review runs inside the customer's infrastructure; code and diffs never leave their perimeter, forge token lives for a single run.
- Product model: deterministic review of PRs/MRs for GitHub and GitLab. Policy is a versioned `tln` ruleset in the customer repo, read from the base branch, so a PR cannot rewrite the rules it is judged by; the model is called only where a rule asks for it (`do llm_review`), and its answer re-enters the engine as a fact. Rerun on the same commit is a cache hit with no token spend.
- Onboarding is itself an agent (talooner-skills): interviews the customer about sensitive paths, writes the first ruleset, tests and workflow, and opens a draft PR.
- Benchmark on a real MR (200 files, +7,000 / −1,000 lines): ~30 s and ~$0.10 versus $5.5–28 for a chat-model review; on 20 files, 14 s versus roughly 40 minutes of senior review. `talooner_*` Prometheus metrics and a Grafana dashboard cover auto-approval rate, LLM cost per review, and breakdown by plugin and model.

**tln — DSL and rules engine (github.com/opentalon/tln-language)**

- Compiler and runtime in Go: lexer, parser, validator, query planner, inference over facts. Rules read like English, so a domain expert writes and audits them without programming.
- FactStore on Datalevin (Datalog, full-text search): every firing is explainable, returned as a trace of facts, rule and threshold — no black box. ML primitives (anomaly detection, forecasting, clustering, classification) as language keywords, thresholds learned per tenant.

**Selected contract and community work**

- AI-assisted migration of a 2016 Ember.js codebase to React in three months: prompt design and markdown context artifacts that kept the migration coherent across sessions.
- CI/CD and quality gates for Ruby on Rails: RuboCop, Brakeman, Strong Migrations.
- Engineering blog zhisme.com — 10+ articles on AI infrastructure and LLM orchestration.

### Senior Ruby on Rails Developer — Tokentech

July 2025 — December 2026 · Remote · Fintech / crypto exchange (NDA)

Ruby on Rails 7.2 / 8.1, Ruby 3.4, PostgreSQL, MySQL, Redis, RabbitMQ (AMQP), Sidekiq, Solid Queue, RSpec, Docker, Kubernetes / OpenShift, Argo CD, Tekton CI; LLM-assisted development.

- Used LLM-assisted development in daily work: prompt and context design for legacy Rails refactoring, test generation, code review and security remediation, with verification through RSpec and CI.
- Delivered API integrations with major banks — Sberbank and T-Bank — for statement import, balance monitoring and deposit/withdrawal accounting events.
- Developed and maintained multiple Rails services: exchange backend, accounting/ledger and liquidity management; extended event processing for trading and payment operations with idempotent handlers.
- Improved reliability of background jobs and messaging: Solid Queue queues, AMQP connection pooling, TLS for AMQP, quorum queue support and AMQP event logging.
- Upgraded Rails and Ruby across services (Rails 7.1 → 7.2 → 8.1, Ruby 3.4), migrated the frontend build from Webpack to Vite, optimized N+1 queries and added RSpec coverage.
- Hardened security and code quality: shared RuboCop/Brakeman/Strong Migrations rules, pre-commit hooks and CI gates, dependency CVE and static-analysis remediation, Pundit policies, real-time session invalidation.
- Contributed Kubernetes/OpenShift GitOps manifests (Argo CD) and Tekton image build pipelines; reviewed Ruby and Go code across the team.

### Team Lead — RocketWork

November 2023 – May 2025 · Moscow · Fintech, B2B SaaS

Ruby on Rails, Go, React, PostgreSQL, Kubernetes, ArgoCD, GitHub Actions, Grafana, Kibana, Sentry.

B2B HR platform for electronic document management: a Rails monolith surrounded by Go services.

- Took a frozen product with no production users to the first paying customers in six months as the only engineer, then hired and led a team of five.
- Worked on the Rails monolith and designed a configurable HR workflow engine (JSON form builder, approval chains).
- Configured Yabeda Rails metrics, business KPI dashboards in Grafana, request trace_id in Kibana and Sentry error tracking.
- Built the delivery process from scratch: review under 24 h, releases via Helm + ArgoCD (50+ production deploys), incident detection from hours to under five minutes.

### Senior Backend Developer — Emerchantpay

January 2021 – November 2023 · Bulgaria · Payment processing

Ruby on Rails, MySQL, Sidekiq, React, Elasticsearch, Jenkins, Docker, AWS.

Payment gateway serving 10,000+ merchants across banking integrations, over $5M monthly volume.

- Built Latin American bank integrations from scratch: XML/SOAP APIs, SFTP batch transfers with PGP encryption, Sidekiq cron for transaction state sync.
- Automated transaction reconciliation across systems, cutting manual reconciliation work by 80%.
- Did incremental legacy cleanup during feature work — updated base classes and removed dead code in a live payment codebase.
- Fixed critical vulnerabilities from production audits (path traversal CWE-22, XLSX injection) and drove the gateway through PCI DSS.
- Mentored 3 junior developers through code reviews and pair programming.

### Backend Developer — Noveo

June 2018 – January 2021 · Novosibirsk · IT outsourcing, retail analytics

Ruby on Rails, React, TypeScript, MongoDB, MySQL, Redis, Elasticsearch, Docker, GitLab CI.

Enterprise customer feedback platform for retail chains.

- Refactored a legacy Rails codebase: extracted fat controllers and models into service objects; rebuilt the admin constructor and moved the end-user questionnaire to React + Rails API.
- Migrated the analytics engine from MongoDB to Elasticsearch — dashboard load from ~2 minutes to 5–10 seconds.
- Raised automated test coverage from ~30% to ~75%.
- Implemented SAML 2.0 SSO (Okta, Azure AD) and designed the schema for federated users.
- Mentored 3 interns through code reviews and pair programming; 2 were hired afterwards.

### Junior Developer — Point Rouge (Magtuner SA)

March 2016 – May 2018 · Lausanne, Switzerland · Education

Ruby on Rails, Ember.js, Elixir, MySQL, Redis, WebSockets.

- Built full-stack CRUD features with an Ember.js frontend and Rails backend, including a document ACL permission system for shared resources.
- Built a collaborative editing lock/unlock system in Elixir and a real-time notification service over WebSocket (~50 concurrent connections, 99.9% uptime).

## Selected skills

LLM orchestration · multi-provider routing · provider evaluation · prompt engineering · RAG · MCP · AI agents · tool/function calling · prompt injection prevention · AI security · LLMOps · LLM-assisted development · AI code review · Go · gRPC/Protobuf · Ruby on Rails · PostgreSQL / MySQL · RabbitMQ (AMQP) · Redis · Sidekiq / Solid Queue · Docker · Kubernetes / OpenShift · Helm · Argo CD · GitHub Actions / GitLab CI / Tekton CI · Prometheus / Grafana · RSpec · technical writing

## Education

**BSc, Computer Science and Computer Engineering**, Sevastopol State University, 2014–2018 — systems engineer

## Certifications

**Anthropic — Introduction to Agent Skills**, 2026

**Complete Guide to Elasticsearch**, Udemy, 2020

## Languages

Russian — native · English — C1, five years in international teams
