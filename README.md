# Study 03 – Modular Monolith vs. Microservices

> **Status:** ⚪ Draft – hypotheses are preliminary and **not yet pre-registered**. The full study design follows once the microservice variant of the reference application exists.

## Goal

Quantify the technical costs and benefits of distribution, so that an architect can decide on an informed basis whether a system should be built as a modular monolith or as microservices.

Both variants are **modular**. The difference is whether the modules run in one process or are distributed across services.

**Viewpoint:** solution architect choosing the structure of a new system; enterprise architect defining guidelines for it.

## Draft Hypotheses

| ID | Quality attribute | Hypothesis |
|----|-------------------|------------|
| H1 | Changeability | Local changes show no relevant difference (< 20 %). Cross-domain changes affect at least 2× as many deployables in the microservice variant and require API changes between services. |
| H2 | Performance | Under the same steady load, the p95 latency of the checkout is at least 30 % higher with microservices. |
| H3 | Operations & cost | At the same load, microservices cause at least 2× the infrastructure cost and require at least 3× the IaC code. |
| H4 | Resilience | If the payment domain crashes, product pages remain ≥ 99 % available with microservices and < 95 % with the modular monolith. |
| H5 | Security overhead | Zero-trust authentication (every service validates the JWT itself) increases the checkout p95 latency by at least 10 % with microservices compared to no authentication. With the modular monolith, the increase is at most 5 %, because the token is validated only once. |

## Authentication Modes

| Mode | Description |
|------|-------------|
| `none` | No authentication (baseline) |
| `zero-trust` | Every deployable validates the JWT itself. In the modular monolith this means one validation per request; with microservices, one per service in the call chain. |

JWTs are validated against a static public key from configuration – no identity provider and no key download at startup. Pre-generated tokens are used by the load generator. The mode is switchable via `AUTH_MODE`.

## Predefined Change Requests

These are defined in advance and must **not** be implemented in the reference application before the study:

- **CR1 (local):** product attribute "brand", including search
- **CR2 (cross-domain):** discount vouchers (order, payment, product)
- **CR3 (new domain):** returns with refund and restocking

## Known Limitation

The main argument for microservices is organisational: independent teams that develop and deploy autonomously. This study is carried out by a single developer and therefore measures only the **technical** costs and benefits of distribution. The result answers: *What do microservices cost technically – and how large would the organisational benefit have to be to justify these costs?*

## Related

- System under test: [`shop-reference-app`](../shop-reference-app)
- Cold start behaviour of both topologies: Study 01 – Java Native Compilation on Serverless Containers (Phase 2)both topologies: Study 01 – Java Native Compilation on Serverless Containers (Phase 2)
