# Kafka Basics

Concept note (theory + interview prep), basics only. Follows [22_WebSocket-Scaling-Backplane-And-Reliability.md](../04_APIs-And-Realtime/22_WebSocket-Scaling-Backplane-And-Reliability.md).

---

## 1. Problem

The Order service must tell many services "order placed" (email, stock, analytics, search, billing).

- A queue (RabbitMQ) **deletes a message once it is consumed**. A service added later can't see old events, and nothing can be replayed.
- At very high volume (100,000+ events/sec) a traditional broker struggles.

## 2. Core idea: a distributed, append-only log

Messages are **not deleted when read**. They stay for a retention period (say 7 days). Each consumer keeps its own position (**offset**).

```
Topic "orders":  [0][1][2][3][4][5][6] ... new messages appended at the end
                  ^                 ^
        Analytics offset=2     Email offset=6
```

Analytics is slow and Email is fast; they don't affect each other. A new service can start from offset 0 and replay everything.

```csharp
await producer.ProduceAsync("orders", new Message<string, string>
{
    Key = orderId, Value = json    // key decides the partition
});
```

## 3. Kafka vs RabbitMQ

| | RabbitMQ | Kafka |
|---|---|---|
| After read | Message deleted | Message kept (retention) |
| Replay | No | **Yes** |
| Who tracks position | Broker (acks) | Consumer (offset) |
| Model | Smart broker, routes messages (exchanges, queues) | Dumb log, smart consumers |
| Ordering | Per queue, lost with multiple consumers | Guaranteed **per partition** |
| Throughput | Tens of thousands/sec | Hundreds of thousands to millions/sec |
| Best for | Task queues, routing, retries, delays | Event streaming, replay, analytics, many consumers |

Rule of thumb:
- Work done once per message (send email, process payment): **RabbitMQ**.
- A stream many services read, replay needed, or very high volume: **Kafka**.

### Real example: where RabbitMQ falls short

E-commerce with 20M users, about 200,000 events/sec; Search, Recommendations, Fraud, Analytics, Email all consume the same events.

1. **Consumer bug:** Recommendation service processes events wrongly for 2 days. RabbitMQ: messages already deleted. Kafka: reset the offset to Monday and replay.
2. **New team later:** Fraud team wants the last 30 days. RabbitMQ: nothing. Kafka: new consumer group from offset 0.
3. **Many consumers:** RabbitMQ copies each message once per queue (5 teams = 5 copies). Kafka stores it **once**.
4. **Volume:** Kafka writes sequentially to disk and splits work across partitions.

Real companies: LinkedIn (built Kafka for activity tracking), Uber (trip and location events), Netflix (playback events).

## 4. Partitions

One log can't scale. A topic is split into N independent partitions, spread across brokers.

```
Topic "orders" (3 partitions)
Partition 0: [0][1][2][3]...     Broker 1
Partition 1: [0][1][2]...        Broker 2
Partition 2: [0][1][2][3][4]...  Broker 3
```

- Writes spread across brokers; consumers read in parallel.
- Each partition has its own offsets. "Partition 1, offset 2" identifies one message.
- A message goes to **exactly one partition**, never all. Partitions split data; they are not copies.
- Replication is separate: each partition is copied to other brokers for safety (replication factor, usually 3).

| | Partitioning | Replication |
|---|---|---|
| Purpose | Scale | Safety |
| Message stored in | 1 partition | That partition's copies |

### Key decides the partition

`partition = hash(key) % number_of_partitions`

| Key | Result |
|---|---|
| `customer-42` | Always the same partition |
| No key | Round-robin (no ordering guarantee) |

**Ordering is per partition only.** Events with the same key stay in order; different keys have no order between them (fine, they're unrelated). Choosing the key = choosing what must stay ordered (`orderId`, `customerId`).

### Trade-offs
- More partitions = more parallelism, but more overhead (files, recovery time, rebalancing).
- Adding partitions later changes `hash % N`, so a key may move and per-key ordering breaks briefly. Plan the count upfront.
- **Hot partition:** one very busy key overloads its partition (same as hot key in Redis/NoSQL).

## 5. Consumer groups

Consumers sharing a `GroupId` form a group. Kafka divides the partitions among them, so each message goes to **only one consumer in the group**.

```csharp
var config = new ConsumerConfig
{
    BootstrapServers = "localhost:9092",
    GroupId = "email-service",
    AutoOffsetReset = AutoOffsetReset.Earliest,
    EnableAutoCommit = false
};
using var consumer = new ConsumerBuilder<string, string>(config).Build();
consumer.Subscribe("orders");

while (true)
{
    var result = consumer.Consume(ct);
    await SendEmail(result.Message.Value);
    consumer.Commit(result);            // save my offset
}
```

Simple picture: partitions are checkout counters, consumers are cashiers.

```
3 partitions, group "email-service":
1 consumer:  C1 -> P0, P1, P2
2 consumers: C1 -> P0, P1    C2 -> P2
3 consumers: C1 -> P0   C2 -> P1   C3 -> P2     (ideal)
4 consumers: C4 sits IDLE (no partition left)
```

- **Max parallelism in a group = number of partitions.**
- **Same group:** work is shared (like competing consumers on a queue).
- **Different groups:** each group gets every message (like fan-out).
- Offsets are stored per group, per partition (internal topic `__consumer_offsets`), so "reset analytics to Monday" doesn't touch other groups.

Trade-off: partition count caps consumers per group. When a consumer dies or joins, partitions are reassigned (rebalancing) and processing pauses briefly.

## 6. Interview One-Liners

- Kafka = distributed append-only log; messages stay for the retention period, so consumers can replay.
- Topic is split into partitions for scale; a message goes to one partition chosen by `hash(key)`.
- Ordering is guaranteed per partition only; pick the key by what must stay ordered.
- Partitioning = scale, replication = safety.
- Same consumer group shares partitions; different groups each see every message.
- Max consumers working in a group = number of partitions.
- Kafka for streams, replay and high volume; RabbitMQ for task-style work done once per message.

## 7. Not covered yet (revisit only if needed)

Producer acks and replication details, offset commits and rebalancing, delivery guarantees (at-most-once, at-least-once, exactly-once), retention and log compaction. The Kafka lab was removed from the plan on purpose.
