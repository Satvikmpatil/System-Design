# System-Design
A structured journey through system design fundamentals, distributed systems, architecture diagrams, and real-world design problems.

# System Design Learning Structure

## 1. Fundamentals
- Client-server model, HTTP/HTTPS, REST vs GraphQL vs gRPC
- DNS, CDN, load balancers, proxies (forward and reverse)
- Latency vs throughput, availability vs reliability
- Back-of-the-envelope estimation (QPS, storage, bandwidth)

## 2. Core Building Blocks
- **Databases:** SQL vs NoSQL, indexing, replication, sharding, partitioning
- **Caching:** Redis, Memcached, cache strategies (write-through, write-back, cache-aside), eviction
- **Message queues:** Kafka, RabbitMQ, pub/sub
- **Storage:** object storage (S3), block vs file storage
- **Search:** Elasticsearch, inverted index

## 3. Distributed Systems Concepts
- CAP theorem, PACELC
- Consistency models (strong, eventual)
- Consensus (Paxos, Raft), leader election
- Consistent hashing
- Idempotency, retries, exactly-once vs at-least-once
- Distributed transactions (2PC, Saga)

## 4. Scalability and Reliability Patterns
- Horizontal vs vertical scaling
- Rate limiting, circuit breaker, backpressure
- Microservices vs monolith, API gateway, service discovery
- Observability: logging, metrics, tracing
- Fault tolerance, disaster recovery

## 5. Low-Level Design (LLD)
- OOP, SOLID, design patterns
- Class and schema design (e.g. parking lot, BookMyShow)

## 6. Classic Case Studies (High-Level Design)
Practice in roughly this order:
1. URL shortener
2. Rate limiter
3. Key-value store
4. Pastebin / Dropbox
5. Twitter / news feed
6. Chat app (WhatsApp)
7. YouTube / Netflix
8. Uber / ride-sharing
9. Notification system
10. Web crawler / search autocomplete

## 7. Interview Framework (for each case study)
1. Clarify requirements (functional and non-functional)
2. Estimate scale
3. Define APIs and data model
4. Draw the high-level design
5. Deep dive into bottlenecks
6. Discuss trade-offs and failure handling

## Resources
- *Designing Data-Intensive Applications* (Kleppmann), the best deep-dive book
- *System Design Interview* Vol 1 and 2 (Alex Xu)
- ByteByteGo, Hussein Nasser, and Gaurav Sen on YouTube
- The `donnemartin/system-design-primer` GitHub repo

## Suggested Pace
- Weeks 1–2: Fundamentals and building blocks
- Weeks 3–4: Distributed systems concepts
- Weeks 5–8: One case study per few days
- Ongoing: LLD practice and mock interviews
