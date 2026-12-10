# Modular Monolith vs. Microservices

> **Status:** ⚪ Draft – hypotheses are preliminary and **not yet pre-registered**. The full study design follows once the microservice variant of the reference application exists.

What does distribution cost technically, and what does it buy? The study measures both variants of the same modular webshop, in-process vs. distributed, so that architects can decide between a modular monolith and microservices on an informed basis.

**Viewpoint:** solution architect choosing the structure of a new system; enterprise architect defining guidelines for it.

## Quality Attributes Examined

Changeability · Performance · Operations & cost · Resilience · Security overhead

Draft hypotheses: [docs/hypotheses.md](docs/hypotheses.md)

## Documentation

| Document | Content |
|----------|---------|
| [Hypotheses](docs/hypotheses.md) | Draft hypotheses per quality attribute |
| [Study design](docs/study-design.md) | Authentication modes, predefined change requests, known limitation |

## Related

- System under test: [`webshop-reference-app`](https://github.com/enessosa/webshop-reference-app)
- Cold start behaviour of both topologies: [Java Native Compilation on Serverless Containers](https://github.com/enessosa/study-java-native-serverless) (Phase 2)
