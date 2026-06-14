# pubsub-orders — Altrix migration validation fixture

A **minimal, idiomatic** Spring Cloud GCP Pub/Sub app. Unlike `test-altrix`
(a hand-rolled Pub/Sub *framework* — the hardest possible input), this is the
*normal* case the migrator is designed for: direct, conventional Pub/Sub usage.

Use it to validate the Altrix pipeline end-to-end on a realistic project.

## What it does (6 files)
- `OrderPublisher` — publishes via `PubSubTemplate.publish(topic, payload)`
- `OrderSubscriber` — pulls via `PubSubTemplate.subscribe(subscription, handler)` + `message.ack()`
- `PubSubConfig` — topic/subscription name constants
- `Order` — payload record
- `OrderController` — REST trigger
- `application.yml` — `spring.cloud.gcp.pubsub.*`

**Source compiles** (verified with `mvn compile` against `spring-cloud-gcp 5.8.0`).

## What a correct Kafka migration looks like
| Pub/Sub | Kafka |
|---|---|
| `PubSubTemplate` | `KafkaTemplate<String,String>` |
| `pubSubTemplate.publish(topic, payload)` | `kafkaTemplate.send(topic, payload)` |
| `pubSubTemplate.subscribe(sub, handler)` + `ack()` | `@KafkaListener(topics=...)` method |
| `spring-cloud-gcp-starter-pubsub` | `spring-kafka` |
| `spring.cloud.gcp.pubsub.*` | `spring.kafka.*` (bootstrap-servers, consumer.group-id) |

This is the migrator's "style A" (modern Spring Cloud GCP). Expect a near-1:1
file mapping (no framework to delete), so success here = "does the core
transformation work on a clean case."

## Run through Altrix
Upload / point Altrix at this project, run the migration, then compare the
output against the table above (and `mvn compile` it).
