Estructura en codex:

~/.codex/
├── config.toml
└── AGENTS.md

~/.agents/
└── skills/
    ├── rpi-plan/
    │   └── SKILL.md
    └── rpi-implement/
        └── SKILL.md
 └── researcher.toml


repo/
├── AGENTS.md              # sólo si hace falta
└── .agents/
    └── plans/
        └── ...


Si son varios repos dentro de un directorio, en la raiz:
AGENTS.md
```markdown
# Product workspace

This workspace contains three independent Git repositories:

- `backend-aws/`: AWS backend, Go Lambdas, and Pulumi infrastructure.
- `frontend-angular/`: Angular application and its Pulumi infrastructure.
- `frontend-astro/`: Astro application and its Pulumi infrastructure.

## Repository scope

Before modifying a repository:

1. Read that repository's `AGENTS.md`.
2. Run commands from that repository's root.
3. Keep Git operations scoped to that repository.
4. Report changes and verification separately for each repository.

## Cross-repository contracts

Treat these as public contracts:

- HTTP endpoints and request/response schemas;
- authentication claims and authorization behavior;
- asynchronous event names and payloads;
- environment variable names;
- Pulumi stack outputs and configuration keys;
- API URLs, DNS names, CORS behavior, storage identifiers, and CDN behavior.

For cross-repository changes:

- identify the contract owner and every consumer;
- preserve backward compatibility when possible;
- use an expand → migrate → contract rollout for breaking changes;
- state deployment and rollback order explicitly;
- verify every changed repository independently.

## Infrastructure safety

- `pulumi preview` may be used for verification.
- Never run `pulumi up`, `pulumi destroy`, or change a stack automatically.
- Never display or commit secret configuration values.

## Contextual documentation

Read `docs/system-map.md` only for tasks involving more than one repository,
public contracts, deployment order, or infrastructure shared between applications.
```

Y la documentacion de arquitectura
docx/system-map.md

```markdown
# System map

## Repositories

### backend-aws

Owns:

- HTTP APIs;
- authentication and authorization;
- persistence;
- asynchronous events;
- AWS resources used by backend services;
- backend Pulumi stack outputs.

Consumers:

- frontend-angular;
- frontend-astro.

### frontend-angular

Owns:

- authenticated Angular application;
- frontend hosting and delivery infrastructure;
- Angular-specific runtime configuration.

Consumes:

- backend HTTP API;
- authentication configuration;
- selected backend stack outputs.

### frontend-astro

Owns:

- public Astro application;
- Astro hosting and delivery infrastructure;
- public runtime/build configuration.

Consumes:

- public backend endpoints;
- selected backend stack outputs.

## Cross-repository contracts

| Contract | Owner | Consumers | Source of truth |
|---|---|---|---|
| HTTP API | backend-aws | Angular, Astro | `<path>` |
| Authentication | backend-aws | Angular | `<path>` |
| Public API URL | backend Pulumi | Angular, Astro | Pulumi output `<name>` |
| Event schemas | backend-aws | `<consumers>` | `<path>` |

## Deployment principles

- Additive backend changes may be deployed before consumers.
- Consumers must migrate before deprecated fields or endpoints are removed.
- Infrastructure output renames require a compatibility period or coordinated rollout.
- Every cross-repository plan must include rollback order.
```


Para cada repositorio en el AGENTS.md:
```markdown
# Project guidance

## Commands

- Use `pnpm`.
- Run targeted tests before the full suite.
- Full verification: `pnpm verify`.

## Architecture

- Business logic must remain independent of framework code.
- New external integrations must be implemented as adapters.

## Constraints

- Do not edit generated files.
- Do not change public API contracts unless explicitly requested.

## Contextual docs

- Database changes: `docs/database.md`.
- Authentication changes: `docs/auth.md`.
```
