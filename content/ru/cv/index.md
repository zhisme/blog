---
title: "Резюме"
layout: cv
type: cv
locale: ru

name: "Евгений Жданов"
headline: "AI / LLM инженер · Senior Ruby on Rails разработчик"
email: "evdev34@gmail.com"
photo: "/cv/profile.jpg"
location: "Удалённо · GMT+3"
filename: "Zhdanov_Evgeny_AI_LLM_Engineer"

summary_short: "AI / LLM инженер и senior backend-разработчик: LLM-оркестрация и AI-ревью кода в OpenTalon / Talooner (Go, MCP, AI-безопасность), Senior Rails в «Токентех» с LLM-ассистированной разработкой. Английский C1, удалённо."

links:
  - name: "Блог"
    url: "https://zhisme.com"
  - name: "LinkedIn"
    url: "https://www.linkedin.com/in/zhisme/"
  - name: "Telegram"
    url: "https://t.me/zhisme_dev"
  - name: "GitHub"
    url: "https://github.com/zhisme"
---

## О себе

Десять лет backend-разработки, последние два года — LLM-инфраструктура параллельно с full-time работой на Ruby on Rails. Строю слой между API модели и продакшн-системой: multi-provider routing, оценка качества и стоимости, prompt injection prevention, интеграция через MCP и LLM-ассистированные инженерные workflow. Основал и поддерживаю OpenTalon — open source платформу LLM-оркестрации на Go — и Talooner, коммерческое AI-ревью кода на её базе. Также работаю Senior Ruby on Rails Developer в ООО «Токентех», где использую LLM-ассистированную разработку для модернизации легаси, генерации тестов и code review.

Английский C1, пять лет в международных удалённых командах.

## Ключевые компетенции

**LLM-архитектура** — multi-provider routing (OpenAI / Anthropic Claude / DeepSeek), детерминированный пре- и постпроцессинг, топологии агентов, интеграция через MCP, on-prem и single-tenant развёртывание, оценка провайдеров на реальных нагрузках.

**AI-безопасность** — prompt injection prevention, исполнение инструментов в sandbox, изоляция плагинов как отдельных OS-процессов, скоупинг доступа для корпоративных мессенджеров (Teams / Slack), OWASP LLM Top 10.

**LLM-ассистированная разработка** — проектирование промптов и контекстных артефактов для больших кодовых баз, AI-ревью кода, генерация тестов, верификация ответов модели, встраивание LLM-ассистентов в ежедневную разработку на Ruby/Rails.

**Продакшн-backend** — Go и Ruby/Rails сервисы, gRPC/Protobuf, PostgreSQL / MySQL, RabbitMQ (AMQP), Sidekiq / Solid Queue, Kubernetes / OpenShift, Helm, Argo CD, GitHub Actions / GitLab CI, Prometheus / Grafana, PCI DSS / OWASP remediation.

**Коммуникация** — discovery и онбординг у заказчика, проектирование правил и политик вместе с доменными экспертами, технические тексты (zhisme.com, 10+ статей), тимлид команды из пяти человек.

## Опыт работы

### Основатель и AI-инженер (part-time) — OpenTalon / Talooner

Май 2025 — настоящее время · Удалённо · github.com/opentalon

Go, gRPC, Protobuf, LLM API (OpenAI, Anthropic Claude, DeepSeek), MCP, AI-агенты, Datalog/Datalevin, PostgreSQL, Kubernetes, Helm, GitHub Actions, GitLab CI, Prometheus, Grafana.

**OpenTalon — платформа LLM-оркестрации для enterprise (github.com/opentalon)**

- Роутинг без привязки к вендору между OpenAI, Anthropic Claude и DeepSeek: модель выбирается под задачу по качеству, latency и стоимости, с fallback и единым интерфейсом — экономика на токенах без vendor lock-in.
- Построил путь оценки, который делает решения о роутинге защитимыми: одна и та же нагрузка прогоняется по провайдерам и сравнивается по качеству ответа, p95 latency и стоимости задачи, а не по вендорским бенчмаркам.
- Prompt injection prevention: каждый запрос проходит security-проверку до вызова модели, guard-плагины санитизируют tool-результаты прежде, чем их увидит модель — закрывает главный риск OWASP LLM Top 10; одна скомпрометированная интеграция не может отравить контекст или дотянуться до других плагинов.
- Принцип архитектуры «LLM пишет код, runtime держит его безопасным» (по мотивам Cloudflare Code Mode for MCP): модель выдаёт сценарии на ограниченном DSL, грамматика которого не может выразить небезопасную операцию — структурный sandbox вместо политики, которой мы надеемся, что модель следует.
- Изоляция плагинов: каждый плагин — отдельный OS-процесс за gRPC + Protobuf, поэтому ядро сохраняет свою память, а плагины не могут эскалировать привилегии или двигаться латерально. Channel-aware аутентификация для Teams / Slack; MCP как источник фактов для агентов и host-scheduler для периодических задач.

**Talooner — AI-ревью кода для агентской разработки (talooner.com)**

- Внедрил end-to-end в две компании: discovery, проектирование политики на их гайдах и ownership-правилах, тесты правил, CI-workflow, пилот на реальных PR. Ревью идёт в инфраструктуре клиента; код и диффы не покидают контур, токен форжа живёт один прогон.
- Продуктовая модель: детерминированное ревью PR/MR для GitHub и GitLab. Политика — версионируемый ruleset на `tln` в репозитории клиента, читается из base-ветки, поэтому PR не может переписать правила, по которым его судят. Модель вызывается только там, где об этом просит правило (`do llm_review`), а её ответ возвращается в движок фактом: повторный прогон на том же коммите — cache hit без расхода токенов.
- Онбординг сам является агентом (talooner-skills): интервьюирует заказчика о чувствительных путях, пишет первый ruleset, тесты и workflow, открывает draft PR.
- Бенчмарк на реальном MR (200 файлов, +7 000 / −1 000 строк): ~30 с и ~$0.10 против $5.5–28 у ревью чат-моделью; на 20 файлах — 14 с против примерно 40 минут ревью сеньора. Метрики `talooner_*` в Prometheus и дашборд Grafana: auto-approval rate, стоимость LLM на ревью, разрез по плагинам и моделям.

**tln — DSL и движок правил (github.com/opentalon/tln-language)**

- Компилятор и рантайм на Go: lexer, parser, validator, query planner, инференс над фактами. Правила читаются как английский, поэтому доменный эксперт пишет и аудитирует их без программирования.
- FactStore на Datalevin (Datalog, full-text search): каждое срабатывание объяснимо, отдаётся trace из фактов, правила и порога — no black box. ML-примитивы (anomaly detection, forecasting, clustering, classification) как ключевые слова языка, пороги обучаются на данных тенанта.

**Избранная контрактная и open source работа**

- AI-ассистированная миграция кодовой базы Ember.js (2016) на React за три месяца: проектирование промптов и markdown-артефакты, удерживавшие миграцию связной между сессиями.
- CI/CD и quality gates для Ruby on Rails: RuboCop, Brakeman, Strong Migrations.
- Инженерный блог zhisme.com — 10+ статей про AI-инфраструктуру и LLM-оркестрацию.

### Senior Ruby on Rails Developer — ООО «Токентех»

Июль 2025 — Декабрь 2026 · Удалённо · Финтех / криптобиржа (NDA)

Ruby on Rails 7.2 / 8.1, Ruby 3.4, PostgreSQL, MySQL, Redis, RabbitMQ (AMQP), Sidekiq, Solid Queue, RSpec, Docker, Kubernetes / OpenShift, Argo CD, Tekton CI; LLM-ассистированная разработка.

- Использовал LLM-ассистированную разработку в ежедневной работе: проектирование промптов и контекста для рефакторинга легаси на Rails, генерация тестов, code review и устранение замечаний безопасности с проверкой через RSpec и CI.
- Реализовал интеграции с крупными банками — Сбербанком и Т-Банком — для импорта выписок по API, мониторинга балансов и событий учёта депозитов и выводов.
- Разрабатывал и поддерживал несколько Rails-сервисов: backend биржи, бухгалтерию/учёт и управление ликвидностью; развивал обработку событий для торговых и платёжных операций с идемпотентными обработчиками.
- Повышал надёжность фоновых задач и обмена сообщениями: очереди Solid Queue, пул соединений с БД для AMQP, TLS для AMQP, поддержка quorum-очередей и логирование AMQP-событий.
- Обновлял Rails и Ruby в сервисах (Rails 7.1 → 7.2 → 8.1, Ruby 3.4), перевёл сборку фронтенда с Webpack на Vite, оптимизировал N+1-запросы и добавил покрытие RSpec.
- Усиливал безопасность и качество кода: общие правила RuboCop/Brakeman/Strong Migrations, pre-commit хуки и CI-гейты, устранение CVE в зависимостях и замечаний статического анализа, политики Pundit, инвалидация сессий в реальном времени.
- Участвовал в настройке GitOps-манифестов Kubernetes/OpenShift (Argo CD) и сборке образов в Tekton; проводил code review Ruby и Go кода в команде.

### Тимлид / Tech Lead — Рокет Ворк

Ноябрь 2023 — Май 2025 · Москва · b2b.rocketwork.ru — финтех, B2B SaaS

Go, Ruby on Rails, PostgreSQL, gRPC, Protobuf, Kubernetes, Helm, ArgoCD, GitHub Actions, Grafana, Kibana, Sentry.

B2B HR-платформа электронного документооборота; Go-сервисы вокруг Rails-монолита.

- Руководил командой из пяти человек (четыре разработчика, один QA): найм, онбординг, менторинг, 1-on-1, performance review — нулевая текучка за 18 месяцев.
- Принял замороженный продукт без продакшн-пользователей, в одиночку довёл до первых платящих клиентов за шесть месяцев, затем собрал команду.
- Спроектировал конфигурируемый HR workflow-движок (JSON-конструктор форм, цепочки согласований) и Go-сервис электронной подписи (CryptoPro, gRPC).
- Выстроил процесс поставки с нуля: ревью меньше 24 ч, релизы через Helm + ArgoCD (50+ продакшн-деплоев), observability на Grafana, Kibana и Sentry — обнаружение инцидентов с часов до менее пяти минут.

### Senior Backend Developer — Emerchantpay

Январь 2021 — Ноябрь 2023 · Болгария · emerchantpay.com — процессинг платежей

Платёжный шлюз, 10 000+ мерчантов, оборот более $5M в месяц.

- Технический лидер LATAM-интеграций: подключал банки с нуля (XML/SOAP, SFTP + PGP) и автоматизировал reconciliation транзакций — ручной работы на 80% меньше.
- Устранил критические уязвимости по аудитам OWASP (path traversal CWE-22, инъекции) и провёл шлюз через PCI DSS.
- Фундамент для последующей работы с безопасностью LLM: threat modeling, санитизация ввода, аудит untrusted-данных.

### Backend-разработчик — Noveo

Июнь 2018 — Январь 2021 · Новосибирск · noveogroup.ru — IT-аутсорс, аналитика для розницы

SaaS-платформа сбора обратной связи с аналитикой и прогнозированием.

- Мигрировал аналитический движок с MongoDB на Elasticsearch — дашборды загружаются в 20 раз быстрее.
- Работал с ML-аналитикой и прогнозированием на данных обратной связи: anomaly detection, прогнозы временных рядов.
- Внедрил SAML 2.0 SSO (Okta, Azure AD); поднял покрытие тестами с ~30% до ~75%.

### Junior Developer — Point Rouge

Март 2016 — Май 2018 · Лозанна, Швейцария · magtuner.com — образование

JavaScript, Ember.js, Ruby on Rails, PostgreSQL, Ruby, Elixir, WebSocket, Redis.

- Разрабатывал онлайн-фоторедактор для журналов: frontend на Ember.js, backend на Rails.
- Написал систему real-time уведомлений на Elixir/Phoenix через WebSocket для живых мероприятий (~50 одновременных соединений, 99.9% uptime).

## Ключевые навыки

LLM-оркестрация · multi-provider routing · оценка провайдеров · prompt engineering · RAG · MCP · AI-агенты · tool/function calling · prompt injection prevention · AI-безопасность · LLMOps · LLM-ассистированная разработка · AI-ревью кода · Go · gRPC/Protobuf · Ruby on Rails · PostgreSQL / MySQL · RabbitMQ (AMQP) · Redis · Sidekiq / Solid Queue · Docker · Kubernetes / OpenShift · Helm · Argo CD · GitHub Actions / GitLab CI / Tekton CI · Prometheus / Grafana · RSpec · технические тексты

## Образование

**Бакалавр, информатика и вычислительная техника**, Севастопольский государственный университет, 2014–2018 — инженер-системотехник

## Сертификаты

**Anthropic — Introduction to Agent Skills**, 2026

**Complete Guide to Elasticsearch**, Udemy, 2020

## Языки

Русский — родной · английский — C1, пять лет в международных командах
