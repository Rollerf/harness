# Product workspace

Adapt the repository names and contracts to this workspace before using it.

This workspace contains three independent Git repositories:

- `backend-aws/`: AWS backend, Go Lambdas, and Pulumi infrastructure.
- `frontend-angular/`: Angular application and its Pulumi infrastructure.
- `frontend-astro/`: Astro application and its Pulumi infrastructure.

## Repository scope

Before modifying a repository:

1. Read its `CLAUDE.md` and applicable shared `AGENTS.md`.
2. Run commands from that repository's root.
3. Keep Git operations scoped to that repository.
4. Report changes and verification separately for each repository.

## Cross-repository contracts

Treat HTTP endpoints, request/response schemas, authentication claims,
authorization behavior, asynchronous events, environment variables, Pulumi
outputs, API URLs, DNS, CORS, storage identifiers, and CDN behavior as public
contracts when they are relevant to the requested change.

For cross-repository changes:

- Identify the contract owner and every consumer.
- Preserve backward compatibility when possible.
- Use an expand → migrate → contract rollout for breaking changes.
- State deployment and rollback order explicitly.
- Verify every changed repository independently.

## Infrastructure safety

- `pulumi preview` may be used for verification.
- Never run `pulumi up`, `pulumi destroy`, or change a stack automatically.
- Never display or commit secret configuration values.

## Contextual documentation

Read `docs/system-map.md` only for tasks involving multiple repositories,
public contracts, deployment order, or infrastructure shared between applications.
