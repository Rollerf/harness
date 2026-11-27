# System map

Adapt this example to the real repository names, contract paths, and outputs.

## Repositories

### backend-aws

Owns HTTP APIs, authentication, authorization, persistence, domain events,
backend AWS resources, and backend Pulumi outputs.

Consumers: `frontend-angular` and `frontend-astro`.

### frontend-angular

Owns the authenticated Angular application, its hosting infrastructure, and
Angular runtime configuration. Consumes backend HTTP APIs, authentication
configuration, and selected backend Pulumi outputs.

### frontend-astro

Owns the public Astro application, its hosting infrastructure, and public
runtime/build configuration. Consumes public backend endpoints and selected
backend Pulumi outputs.

## Cross-repository contracts

| Contract | Owner | Consumers | Source of truth |
|---|---|---|---|
| HTTP API | backend-aws | Angular, Astro | Replace with actual schema path |
| Authentication | backend-aws | Angular | Replace with actual configuration path |
| Public API URL | backend Pulumi | Angular, Astro | Replace with actual Pulumi output |
| Event schemas | backend-aws | Identify consumers | Replace with actual schema path |

## Deployment principles

- Additive backend changes may be deployed before consumers.
- Consumers must migrate before deprecated fields or endpoints are removed.
- Infrastructure output renames require a compatibility period or coordinated rollout.
- Every cross-repository plan must include deployment and rollback order.
