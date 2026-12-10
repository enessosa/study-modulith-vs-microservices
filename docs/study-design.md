# Study Design (Draft)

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
