# Awesome-Message-Queuing-Service

# Top Message Queuing Service Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Managed Brokers, Event Streaming & Self-Hosted Messaging Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Message Queuing Services**. These tools decouple producers from consumers—buffering messages, enabling asynchronous processing, and absorbing traffic spikes—so distributed systems can communicate reliably without synchronous coupling.

**Examples** include Amazon SQS, Google Cloud Pub/Sub, Azure Service Bus, Oracle Transactional Event Queues (TxEventQ), Confluent Cloud, Upstash QStash, IronMQ, RabbitMQ, Apache Kafka, NATS, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **mature open-source foundation** spanning multiple messaging paradigms. **RabbitMQ** is the established AMQP broker—multi-protocol, with exchanges, queues, and bindings for flexible routing . **Apache Kafka** is the distributed event streaming platform—partitioned logs for high-throughput, replayable streams . **NATS** is the lightweight, cloud-native messaging system—request/reply, pub/sub, and queue groups with decentralized security . **Redis Streams** provides append-only task queues with consumer groups and pending-entry tracking . The gap versus SaaS is **managed operations and infinite retention**—Confluent Cloud offers Infinite Storage and elastic scaling , while Amazon SQS provides fully managed queue durability with at-least-once delivery .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Amazon SQS](https://aws.amazon.com/sqs/)**  
  **Fully managed message queuing**—secure, durable, and available hosted queues for decoupling distributed systems . **Delivery guarantees**: Standard queues support **at-least-once delivery**; FIFO queues support **exactly-once processing** and high-throughput mode . **Message lifecycle**: producers send messages; consumers poll (pull-based), with a **visibility timeout** preventing duplicate processing while a message is in flight; consumers delete messages after processing . **Retention**: default 4 days, configurable from **60 seconds to 14 days** . **Scaling**: processes each buffered request independently, scaling transparently to handle load spikes . **Best for**: AWS-native teams wanting a managed queue with dead-letter queues, cost allocation tags, and no infrastructure to operate.

- **[Google Cloud Pub/Sub](https://cloud.google.com/pubsub)**  
  **Asynchronous publish/subscribe messaging**—senders decoupled from receivers . **Core components**: **Topics** (named message feeds), **Subscriptions** (interest in receiving messages), **Schemas** (govern message data format), **Publishers**, and **Subscribers** . **Message lifecycle**: publisher sends message → written to storage → delivered to all attached subscriptions → subscriber acknowledges → deleted once all subscriptions acknowledge . **Ack deadline**: configurable time for subscriber to acknowledge; after deadline, message is available for redelivery . **Message states**: acknowledged (acked), unacknowledged (unacked, may be delivered more than once), and negatively acknowledged (nacked—redelivered immediately) . **Best for**: GCP-native teams wanting global pub/sub with at-least-once delivery and schema governance.

- **[Azure Service Bus](https://azure.microsoft.com/en-us/products/service-bus)**  
  **Reliable message queuing and durable publish/subscribe messaging** . **Queues**: **point-to-point** communication—FIFO delivery to competing consumers, with temporal decoupling, load leveling, and loose coupling . **Topics and subscriptions**: **publish/subscribe** pattern—each published message is available to every subscription; subscriptions act as virtual queues receiving copies . **Subscription filters**: rules with filter conditions select which messages a subscription receives; default rule is `true` (all messages) . **Best for**: Azure-native teams needing both queue and topic patterns with subscription filtering.

- **[Oracle Transactional Event Queues (TxEventQ)](https://www.oracle.com/database/)**  
  **High-performance, in-memory queuing and streaming embedded in Oracle Database**—event-driven microservices with transactional guarantees without leaving the database . **Evolution**: Oracle Advanced Queuing (AQ) introduced in late 1990s; AQ Sharded Queues in 12.2; rebranded as **TxEventQ in Oracle Database 21c**; Oracle 23ai added **Kafka-compatible APIs**, RAC-aware partitioning, and multi-cloud integration . **Performance**: classic AQ handles ~2,500 messages/sec on a single node (~2M/day); TxEventQ for higher throughput with partitioned queues, message ordering per producer/event stream, and exactly-once delivery . **Kafka compatibility**: Kafka Java Client API and Kafka JMS Connector support . **No extra cost**: built into Oracle Database—no additional licensing . **Best for**: Oracle-centric enterprises wanting transactional messaging without deploying a separate broker.

- **[Confluent Cloud](https://www.confluent.io/)**  
  **Kafka as a cloud service**—no installing, upgrading, or patching Kafka server components . **Cloud-native design**: **Infinite Storage**, elastic scaling, and uptime guarantee . **Confluent-specific features**: non-Java client libraries, proxies for Kafka producers/consumers, monitoring/observability tools, browser-based UI, enterprise-grade security and data governance . **Server processes**: brokers, topics, **Kafka Connect**, **Schema Registry**, and **ksqlDB** . **Best for**: teams wanting Kafka without operational ownership—accepting managed-service pricing.

- **[Upstash QStash](https://upstash.com/qstash)**  
  **Serverless message queue with built-in retry mechanisms**—works with any HTTP endpoint . **Automatic retry**: exponential backoff—by default 3 attempts, configurable for critical tasks; understands HTTP status codes to distinguish temporary from permanent failures . **Dead Letter Queue (DLQ)**: failed requests land in DLQ for manual inspection and one-click replay . **No infrastructure**: fully serverless—no brokers to manage . **Use cases**: wrapping third-party API calls (OpenAI, email, payments) so failed requests are queued and retried automatically . **Best for**: serverless and Jamstack teams wanting HTTP-based queuing with automatic retries and no broker infrastructure.

- **[IronMQ](https://www.iron.io/)**  
  **Elastic message queue built for the cloud**—easy to use, runs on cloud infrastructure, with reliable delivery and cloud-optimized performance . **Protocol**: **HTTP with JSON payloads and OAuth authentication**—standards familiar to cloud developers . **Push and pull queues**: can toggle queue type by sending `push_type: pull`; messages on a push queue at the time of change remain on the queue . **Client libraries**: common languages plus frameworks like Celery, Yii, Laravel, DelayedJob . **Positioning**: IronMQ argues self-managed queues are hard to make highly scalable and reliable—requiring multiple instances across zones/regions and redundancy at every layer . **Best for**: teams wanting HTTP/JSON-based cloud queuing without AMQP or broker operations.

## Open-Source GitHub Projects

- **[RabbitMQ](https://github.com/rabbitmq/rabbitmq-server)**  
  **Open-source message broker implementing AMQP**—accepts, stores, and forwards messages . **Core model**: **producers** send messages to **exchanges**; **queues** buffer messages; **consumers** receive from queues . **Routing**: exchanges route messages to queues whose **binding patterns** match the message's **routing key**—enabling flexible pub/sub, topic, and direct routing . **Protocols**: AMQP 0-9-1 and **AMQP 1.0** (RabbitMQ 4.0+) over port 5672 . **Performance**: meshIQ 2026 benchmark found RabbitMQ led **low-concurrency point-to-point** and **AMQP 1.0 batch-equals-one** tests; native request-reply latency ~1.23ms at 1KB . **Best for**: teams wanting a proven, multi-protocol broker with flexible routing—accepting operational ownership.

- **[Apache Kafka](https://github.com/apache/kafka)**  
  **Open-source distributed event streaming platform**—handles large volumes of real-time data . **Core model**: **topics** as partitioned, replayable logs; **producers** write, **consumers** read; **Kafka Connect** for integrations . **Use cases**: real-time streaming applications, event-driven microservices, data pipelines . **Confluent relationship**: Confluent was founded by Kafka's creators; Confluent Platform is a specialized Kafka distribution with additional features, while Confluent Cloud is managed Kafka . **Best for**: teams needing high-throughput, replayable event streaming—accepting operational complexity or managed-service cost.

- **[NATS](https://github.com/nats-io/nats-server)**  
  **Simple, secure, production-proven messaging for modern distributed systems**—lightweight, resilient, extremely performant . **Multi-modal**: **request/reply**, **pub/sub**, and **load-balanced queues** in one system . **Subject-based routing**—not IP-based; message-based, not packet/byte streams . **Security**: **Operators → Accounts → Users** hierarchy with NKeys (Ed25519) and signed JWTs—decentralized, multi-tenant security . **Self-healing**: client/server connections reconnect automatically; auto-discovery exchanges topology; rolling upgrades and scaling with zero downtime . **Leaf nodes**: hub-and-spoke topologies bridging separate security domains—IoT, mobile, POS, edge . **Best for**: cloud-native, edge, and IoT teams wanting lightweight, secure, self-healing messaging.

- **[Redis Streams](https://redis.io/docs/data-types/streams/)**  
  **Append-only task queues with consumer groups**—durable and coordinated, unlike pub/sub . **Core commands**: `XADD` to add tasks, `XREADGROUP` to pull tasks in workers, `XACK` to mark complete . **Crash recovery**: unprocessed tasks stay in the **pending list** and are automatically reassigned when a service restarts—tasks survive crashes . **Processing history**: query what happened, replay processing for debugging, let new services catch up . **Critical caveats**: **memory management is your responsibility**—tasks stay in memory until explicitly trimmed; higher latency than pub/sub due to persistence and ack tracking; tasks don't auto-expire . **Best for**: AI backend teams queuing inference requests, multi-step pipelines, and long-running operations needing retry—accepting memory management responsibility.

### Additional Strong Open-Source Options

- **Apache ActiveMQ** — Open-source multi-protocol broker (JMS, AMQP, MQTT, STOMP). meshIQ 2026 benchmark found ActiveMQ led **batched and large-message workloads**—durable throughput above 34,000 messages/sec at batch size 1,000; lowest request-reply latency in the 100KB test . **Best for**: teams needing JMS-centric messaging with strong batched throughput.
- **Apache Artemis** — Open-source multi-protocol broker (JMS, AMQP, STOMP, MQTT). meshIQ 2026 benchmark found Artemis led **several durable workloads**—especially high-concurrency tests; in one 1KB high-concurrency JMS test at batch size 1, Artemis delivered nearly **14× the throughput of ActiveMQ**; also led durable pub/sub fan-out and large-message high-batch scenarios . **Best for**: teams needing high-concurrency durable messaging and pub/sub fan-out.

**Frameworks for building custom systems**: For **flexible routing with AMQP**, **RabbitMQ** provides exchanges, bindings, and routing keys—with strong low-concurrency and native-protocol performance . For **high-throughput replayable event streaming**, **Apache Kafka** provides partitioned logs and Kafka Connect—with Confluent Cloud as the managed path . For **lightweight, secure, self-healing messaging**, **NATS** provides subject-based routing and decentralized multi-tenant security . For **task queues with crash recovery**, **Redis Streams** provides consumer groups and pending-entry tracking—accepting memory management . For **JMS-centric high-concurrency durable workloads**, **Apache Artemis** leads meshIQ's benchmark . For **batched and large-message workloads**, **Apache ActiveMQ** leads . **No open-source project matches Amazon SQS's fully managed durability** or **Confluent Cloud's Infinite Storage and elastic scaling** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **No single broker wins across all workloads**: meshIQ's 2026 benchmark found **Apache Artemis led high-concurrency durable workloads**, **ActiveMQ led batched and large-message workloads**, and **RabbitMQ led low-concurrency and native-protocol tests** . Selection should be tied to application design, message size, persistence requirements, and protocol choice—not headline throughput.
- **Redis Streams requires explicit memory management**: Tasks stay in memory until you trim them—completed tasks don't auto-expire . For high-volume queues, you must add trimming to your code or risk memory growth. Streams also add a few milliseconds of latency compared to pub/sub due to persistence and acknowledgment tracking .
- **RabbitMQ's classic AQ throughput is limited on a single node**: Oracle AQ classic queues handle ~2,500 messages/sec on a single node (~2M/day) . For higher throughput, Oracle recommends **TxEventQ** with partitioned queues and in-memory persistence .
- **Confluent Cloud is not open-source Kafka**: It is a managed service built on Kafka with proprietary enhancements—Infinite Storage, elastic scaling, non-Java client libraries, and enterprise security . If you need pure open-source Kafka, self-host Apache Kafka.

---

**Made for platform engineers, backend developers, and architects evaluating message queuing and event streaming infrastructure.**  
Let's make messaging choices more open, workload-aware, and honestly benchmarked.
