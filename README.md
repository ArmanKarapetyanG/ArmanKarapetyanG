![A gopher with a laptop by the fireplace](banner.png)

# Hi, I'm Arman

<img src="photo.jpg" alt="Arman Karapetian" width="170" align="right">

I write backends in Go, mostly the kind where money moves and a message must arrive once, in order, and still be explainable a year later. I like systems that stay calm when things go wrong: clear transaction boundaries, idempotent consumers, and logs that tell the truth.

Based in Limassol, Cyprus. Building software since 2020.

## What I'm working on

**[Error Inspector](https://github.com/ArmanKarapetyanG/error-inspector)** is a recovery console for Kafka dead-letter queues: byte-exact storage in PostgreSQL, a transactional job queue, bulk resend with a fixed boundary, and a UI for the person who has to fix it. One command starts the whole thing.
[Read the short tour](https://armankarapetyang.github.io/error-inspector/) or go straight to [the code](https://github.com/ArmanKarapetyanG/error-inspector).

## Where I've been

| | | |
| --- | --- | --- |
| **Plata** · Limassol | Senior Golang Developer, core banking | 2025 – now |
| **NGR Softlab** · Moscow | Backend Engineer, Go and Python, security analytics | 2023 – 2025 |
| **Reputation House** · Dubai | Backend Engineer | 2022 – 2023 |
| **Etalon-Tech** · Moscow | Backend Developer, Go and Kafka | 2021 – 2022 |
| **Ez-Assets** · remote | Junior Go and Python Developer | 2020 |

A few things I'm glad I got to do along the way:

- Owned a cross-service compensation flow in a core banking system end to end, with a transactional outbox and phased rollout. The production backfill created 2.35M records in two and a half minutes.
- Split a Django monolith into Go services over Kafka, with retries and deduplication.
- Replaced point-to-point integrations with a Kafka data bus, cross-datacentre replication included. End-to-end processing went from 25 minutes to 15.
- Moved service calls from HTTP and gRPC to NATS JetStream and got 15% of processing time back.

## Toolbox

Go · PostgreSQL · Kafka · gRPC · NATS JetStream · ClickHouse · Redis · Kubernetes · Prometheus and Grafana · a bit of React for internal tools

## Say hello

[LinkedIn](https://www.linkedin.com/in/arman-karapetian-7612b7450) · BSc in Software Engineering, MIREA · Russian and English

The older repositories below are from 2021, when I was learning Python. I keep them around the way you keep school notebooks.
