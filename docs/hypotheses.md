# Draft Hypotheses

Both variants are **modular**. The difference is whether the modules run in one process or are distributed across services.

| ID | Quality attribute | Hypothesis |
|----|-------------------|------------|
| H1 | Changeability | Local changes show no relevant difference (< 20 %). Cross-domain changes affect at least 2× as many deployables in the microservice variant and require API changes between services. |
| H2 | Performance | Under the same steady load, the p95 latency of the checkout is at least 30 % higher with microservices. |
| H3 | Operations & cost | At the same load, microservices cause at least 2× the infrastructure cost and require at least 3× the IaC code. |
| H4 | Resilience | If the payment domain crashes, product pages remain ≥ 99 % available with microservices and < 95 % with the modular monolith. |
| H5 | Security overhead | Zero-trust authentication (every service validates the JWT itself) increases the checkout p95 latency by at least 10 % with microservices compared to no authentication. With the modular monolith, the increase is at most 5 %, because the token is validated only once. |
