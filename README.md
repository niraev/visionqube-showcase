# VisionQube: architecture showcase

**Reads the plan lines on a trading screenshot and turns them into a structured, reviewable plan file. Node.js · Fastify · PostgreSQL · OpenAI vision · MCP · React Native**

> The source code is private. This repository describes what the product does and how it is built. It contains no code, keys, prompts, server addresses or user data.

## What it does

A trader draws their plan on a chart (the price lines where they would add to the position or add margin) and uploads the screenshots. VisionQube reads those lines and turns them into a structured plan file. [DCAQube](https://github.com/niraev/dcaqube-showcase) loads that file, and the trader adds the position, budget and exchange details there to model liquidation risk.

The hard part is not calling a vision model. It is **not trusting it**:

- **Evidence for every field.** Each screenshot is read separately, and the model must return, for each value, where on the screen it found it. Numbers without supporting evidence are rejected. Ambiguous readings stay empty instead of being guessed.
- **Cross-screen conflicts are surfaced, not hidden.** If two screenshots disagree, the field is left empty and both candidates are kept for the user to choose.
- **Strict contract.** Output is validated against a versioned schema in three stages: transport shape, domain rules and the fields the plan actually needs. Export is only allowed after the data is complete and the user has reviewed it.
- **Confidence is labeled honestly.** Model confidence is shown as uncalibrated, and the user reviews every result.

## Architecture

```mermaid
flowchart LR
    subgraph Clients
        TG[Telegram Mini App]
        WEB[Web app]
        RN[iOS app<br/>React Native]
    end

    TG --> API
    WEB --> API
    RN --> API

    subgraph Server["Node.js server"]
        API[Fastify API<br/>sessions · CSRF · rate limits · zod validation]
        Q[Quota + budget<br/>reservation]
        V[Vision adapter<br/>fixed provider, strict JSON]
        C[Contract validator<br/>+ evidence merge]
        MCP[MCP server]
    end

    API --> Q --> V --> C --> API
    V -->|vision model| OAI[OpenAI Responses API]
    API --> PG[(PostgreSQL)]
    API --> IMG[sharp<br/>image normalization]
    AGENT[AI assistants<br/>via MCP] --> MCP --> API
    TGP[Telegram Stars] -->|payment updates| API
```

## Components

| Part | Stack | Notes |
|---|---|---|
| API server | Node.js, Fastify, `@fastify/rate-limit`, zod | Same-origin + CSRF protection, server-owned provider keys, bounded request sizes and timeouts |
| AI pipeline | OpenAI Responses API (vision, strict JSON output), sharp | One request per screenshot, evidence-backed fields, synthetic adapter for tests |
| Data | PostgreSQL in production, SQLite for local development, SQL migrations | Users, sessions, memberships, quotas, jobs, payment records |
| MCP | Model Context Protocol server and client SDKs | Lets AI assistants connect to VisionQube and use it as a tool |
| Clients | Telegram Mini App, responsive web app (TR/EN, light/dark), React Native iOS app on TestFlight | |
| Payments | Telegram Stars subscriptions | Upgrading mid-period carries unused analysis credits over |
| Evaluation | Browser-based labeling workspace, scoring and reports | Measures extraction accuracy on real screenshots before model or prompt changes |

## Cost and abuse control

AI calls cost real money, so every analysis goes through one path:

**session → membership → consent → atomic budget reservation → model call → validate result → recheck membership → respond**

- The budget check and the reservation happen in one database transaction, so two parallel requests can't both spend the last credit.
- Each user can run only one analysis at a time, even across sessions.
- Clients can't choose the provider, model, endpoint or price. The server decides.
- An anonymous demo runs on synthetic data and never calls the model.

## Engineering practices

- **Test environment first.** Every change is verified with a separate test bot, test database and payments switched off, then promoted to production.
- **About 80 automated test files** covering the contract, extraction, HTTP security, payments, quotas, MCP and migrations.
- **Evaluation before shipping.** Changes to the model or prompt are measured against a labeled set of real screenshots, not judged by eye.

---

Built solo by [Mert Tellioglu](https://github.com/niraev), working AI-first with AI coding agents.
