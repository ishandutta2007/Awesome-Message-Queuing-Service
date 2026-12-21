<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Message Queuing Service Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📬 Awesome-Message-Queuing-Service

## 🚀 Top Message Queuing Service Ecosystem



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



## 📊 Sector Overview & Market Dynamics

The global message queuing and event streaming software market is estimated at **$4B–$6B+ annually** (growing ~15–20% CAGR) as cloud-native microservices, AI pipelines, and real-time analytics drive asynchronous architectures. The sector is **moderately fragmented**: hyperscalers (AWS SQS, Google Cloud Pub/Sub, Azure Service Bus) dominate cloud-native managed queuing, while open-source and specialized vendors (Kafka/Confluent, RabbitMQ, NATS, Redis) compete across high-throughput streaming, edge messaging, and multi-protocol enterprise workloads rather than a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon SQS](https://aws.amazon.com/sqs/)** | Fully managed message queuing (Standard & FIFO queues) for decoupling distributed systems with dead-letter queues and visibility timeouts. | **$0.40 per 1M requests** (Standard) / **$0.50 per 1M requests** (FIFO), billed in 64 KB payload chunks. | **Always Free:** 1M requests/month (Standard & FIFO combined). | **Amazon:** ~$638B+ annual revenue (~$2.3T+ market cap) |
| **[Google Cloud Pub/Sub](https://cloud.google.com/pubsub)** | Asynchronous publish/subscribe messaging with topics, subscriptions, schema governance, and at-least-once delivery. | **$40 per TiB** (~$0.039/GiB) for standard message delivery throughput; **$50 per TiB** for BigQuery subscriptions. | **Always Free:** First 10 GiB of message delivery throughput/month; first 24 hours of message storage free. | **Alphabet (Google):** ~$350B+ annual revenue (~$2.1T+ market cap) |
| **[Azure Service Bus](https://azure.microsoft.com/en-us/products/service-bus)** | Reliable enterprise message queuing (FIFO) and durable pub/sub topics with subscription filters. | **Basic:** ~$0.05 per 1M operations (queues only). **Standard:** ~$10/month base + tiered operations (~$0.20–$0.80/1M). **Premium:** ~$0.93/MU-hour (~$677/mo). | **30-day Free Trial:** $200 Azure credit for new accounts (no permanent always-free tier). | **Microsoft:** ~$245B+ annual revenue (~$3.0T+ market cap) |
| **[Oracle Transactional Event Queues (TxEventQ)](https://www.oracle.com/database/)** | High-performance, in-memory queuing and streaming embedded in Oracle Database with transactional guarantees and Kafka-compatible APIs. | **Included at $0 extra cost** with Oracle Database / OCI Autonomous Database (no separate broker license). | **Always Free:** Up to 2 Always Free Autonomous Databases on OCI; **30-day Free Trial** with $300 cloud credits. | **Oracle:** ~$53B+ annual revenue (~$450B+ market cap) |
| **[Confluent Cloud](https://www.confluent.io/)** | Managed Apache Kafka as a cloud service with Infinite Storage, elastic scaling, Kafka Connect, Schema Registry, and ksqlDB. | **Basic:** Pay-as-you-go hourly consumption; **Standard:** starts ~$0.75/eCKU-hour (~$1,000–$3,000/mo); **Enterprise:** ~$1.75–$2.25+/eCKU-hour. | **30-day Free Trial:** $400 in free credits (whichever expires first: 30 days or $400). | **Confluent (IBM):** $1.17B annual revenue (FY25) / ~$11.1B acquisition valuation |
| **[Upstash QStash](https://upstash.com/qstash)** | Serverless HTTP-based message queue with built-in exponential backoff retries and Dead Letter Queue (DLQ). | **$1 per 100,000 messages** (pay-as-you-go, $0 monthly base fee). | **Always Free:** Up to 1,000 messages/day. | **Upstash:** >$1M ARR (2024); $11.9M total funding (Series A) |
| **[IronMQ](https://www.iron.io/)** | Cloud-native HTTP/JSON message queue with push/pull queues and OAuth authentication. | **Entry:** $399/month (100M API requests/mo, 128 KB max); **Standard:** $799/mo; **Premium:** $1,249/mo. | **Always Free (Basic):** 100K API requests/month (64 KB max); **14-day Free Trial:** 10M API requests & unlimited queues. | **Iron.io (Xenon Ventures):** Private (undisclosed revenue); ~$16.6M–$17.4M funding prior to 2017 acquisition |



## 🛠️ Open-Source GitHub Projects

- **[Redis Streams](https://github.com/redis/redis)** [![GitHub stars](https://img.shields.io/github/stars/redis/redis?style=social&color=white)](https://github.com/redis/redis/stargazers)  
  **Append-only task queues with consumer groups**—durable and coordinated, unlike pub/sub. **Core commands**: `XADD` to add tasks, `XREADGROUP` to pull tasks in workers, `XACK` to mark complete. **Crash recovery**: unprocessed tasks stay in the **pending list** and are automatically reassigned when a service restarts. **Critical caveats**: memory management is your responsibility—tasks stay in memory until explicitly trimmed. **Best for**: AI backend teams queuing inference requests and multi-step pipelines needing retry.

- **[Apache Kafka](https://github.com/apache/kafka)** [![GitHub stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  **Open-source distributed event streaming platform**—handles large volumes of real-time data. **Core model**: **topics** as partitioned, replayable logs; **producers** write, **consumers** read; **Kafka Connect** for integrations. **Best for**: teams needing high-throughput, replayable event streaming—accepting operational complexity or managed-service cost.

- **[NSQ](https://github.com/nsqio/nsq)** [![GitHub stars](https://img.shields.io/github/stars/nsqio/nsq?style=social&color=white)](https://github.com/nsqio/nsq/stargazers)  
  **Realtime distributed messaging platform** designed to operate at scale, handling billions of messages per day. **Architecture**: decentralized topology with no single point of failure (`nsqd`, `nsqlookupd`), automatic service discovery, and built-in HTTP/TCP protocols. **Best for**: teams wanting a simple, horizontally scalable, ops-friendly distributed queue in Go.

- **[NATS](https://github.com/nats-io/nats-server)** [![GitHub stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  **Simple, secure, production-proven messaging for modern distributed systems**—lightweight, resilient, extremely performant. **Multi-modal**: **request/reply**, **pub/sub**, and **load-balanced queues** in one system with JetStream persistence. **Security**: Operators → Accounts → Users hierarchy with NKeys (Ed25519) and signed JWTs. **Best for**: cloud-native, edge, and IoT teams wanting lightweight, self-healing messaging.

- **[Apache Pulsar](https://github.com/apache/pulsar)** [![GitHub stars](https://img.shields.io/github/stars/apache/pulsar?style=social&color=white)](https://github.com/apache/pulsar/stargazers)  
  **Cloud-native, distributed messaging and streaming platform** with separated compute (brokers) and storage (Apache BookKeeper). **Features**: native multi-tenancy, geo-replication, tiered storage, and unified queuing + streaming semantics. **Best for**: large enterprises needing multi-tenant, geo-replicated messaging and streaming.

- **[RabbitMQ](https://github.com/rabbitmq/rabbitmq-server)** [![GitHub stars](https://img.shields.io/github/stars/rabbitmq/rabbitmq-server?style=social&color=white)](https://github.com/rabbitmq/rabbitmq-server/stargazers)  
  **Open-source message broker implementing AMQP**—accepts, stores, and forwards messages. **Core model**: producers send messages to **exchanges**; **queues** buffer messages; consumers receive from queues. **Protocols**: AMQP 0-9-1 and **AMQP 1.0** (RabbitMQ 4.0+). **Best for**: teams wanting a proven, multi-protocol broker with flexible routing.

- **[Redpanda](https://github.com/redpanda-data/redpanda)** [![GitHub stars](https://img.shields.io/github/stars/redpanda-data/redpanda?style=social&color=white)](https://github.com/redpanda-data/redpanda/stargazers)  
  **Kafka-API-compatible streaming data platform** written in C++ with no JVM or ZooKeeper dependencies. **Performance**: engineered for low tail-latency and high throughput on modern NVMe hardware. **Best for**: teams wanting Kafka compatibility with simpler single-binary operations and lower latency.

- **[BullMQ](https://github.com/taskforcesh/bullmq)** [![GitHub stars](https://img.shields.io/github/stars/taskforcesh/bullmq?style=social&color=white)](https://github.com/taskforcesh/bullmq/stargazers)  
  **Fast, reliable Node.js/TypeScript message queue and batch processing** backed by Redis. **Features**: delayed jobs, rate limiting, parent/child job flows, retries with backoff, and sandboxed processors. **Best for**: TypeScript/Node.js applications needing background job queues and workflow orchestration.

- **[Apache ActiveMQ](https://github.com/apache/activemq)** [![GitHub stars](https://img.shields.io/github/stars/apache/activemq?style=social&color=white)](https://github.com/apache/activemq/stargazers)  
  **Open-source multi-protocol broker** (JMS, AMQP, MQTT, STOMP). meshIQ 2026 benchmark found ActiveMQ led **batched and large-message workloads**—durable throughput above 34,000 messages/sec at batch size 1,000. **Best for**: teams needing JMS-centric messaging with strong batched throughput.

- **[Apache Artemis](https://github.com/apache/activemq-artemis)** [![GitHub stars](https://img.shields.io/github/stars/apache/activemq-artemis?style=social&color=white)](https://github.com/apache/activemq-artemis/stargazers)  
  **High-performance, non-blocking multi-protocol broker** (JMS, AMQP, STOMP, MQTT). meshIQ 2026 benchmark found Artemis led **high-concurrency durable workloads** and durable pub/sub fan-out. **Best for**: teams needing high-concurrency durable messaging and pub/sub fan-out.



**Frameworks for building custom systems**: For **flexible routing with AMQP**, **RabbitMQ** provides exchanges, bindings, and routing keys—with strong low-concurrency and native-protocol performance . For **high-throughput replayable event streaming**, **Apache Kafka** provides partitioned logs and Kafka Connect—with Confluent Cloud as the managed path . For **lightweight, secure, self-healing messaging**, **NATS** provides subject-based routing and decentralized multi-tenant security . For **task queues with crash recovery**, **Redis Streams** provides consumer groups and pending-entry tracking—accepting memory management . For **JMS-centric high-concurrency durable workloads**, **Apache Artemis** leads meshIQ's benchmark . For **batched and large-message workloads**, **Apache ActiveMQ** leads . **No open-source project matches Amazon SQS's fully managed durability** or **Confluent Cloud's Infinite Storage and elastic scaling** .



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **No single broker wins across all workloads**: meshIQ's 2026 benchmark found **Apache Artemis led high-concurrency durable workloads**, **ActiveMQ led batched and large-message workloads**, and **RabbitMQ led low-concurrency and native-protocol tests** . Selection should be tied to application design, message size, persistence requirements, and protocol choice—not headline throughput.

- **Redis Streams requires explicit memory management**: Tasks stay in memory until you trim them—completed tasks don't auto-expire . For high-volume queues, you must add trimming to your code or risk memory growth. Streams also add a few milliseconds of latency compared to pub/sub due to persistence and acknowledgment tracking .

- **RabbitMQ's classic AQ throughput is limited on a single node**: Oracle AQ classic queues handle ~2,500 messages/sec on a single node (~2M/day) . For higher throughput, Oracle recommends **TxEventQ** with partitioned queues and in-memory persistence .

- **Confluent Cloud is not open-source Kafka**: It is a managed service built on Kafka with proprietary enhancements—Infinite Storage, elastic scaling, non-Java client libraries, and enterprise security . If you need pure open-source Kafka, self-host Apache Kafka.



## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Message-Queuing-Service&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Message-Queuing-Service&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Message-Queuing-Service**! 🙏 If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute your favorite message queuing tools
- 📢 **Share** it with your team and engineering community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and research!

---

**Made for platform engineers, backend developers, and architects evaluating message queuing and event streaming infrastructure.**  

Let's make messaging choices more open, workload-aware, and honestly benchmarked.
