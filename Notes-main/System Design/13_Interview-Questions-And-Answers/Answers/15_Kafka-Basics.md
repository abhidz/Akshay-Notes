# 15. Kafka Basics: Answers

Questions: [01_Interview-Questions-By-Topic.md](../01_Interview-Questions-By-Topic.md) (Section 15)
Notes: [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md)

**Format for every question**
- **Say it:** the spoken answer, 30 to 60 seconds, first person. Cover it and recite from memory.
- **Why it's true:** the depth behind it, in case they dig.
- **Trap:** the follow-up they ask next, and a one-line reply.
- **More:** where to read the detail and the real code in this repo.

**Honesty note.** This repo has Kafka theory notes only. There is no Kafka code and the Kafka lab was removed on purpose. So I do not say "in my demo". The snippets use the Confluent.Kafka .NET client. The related RabbitMQ and outbox implementation is real and linked where it helps. Settings marked *verify* should be checked against your client and broker version.

---

## 1. 🔥 How does Kafka guarantee ordering and what is the role of the partition key?

**Say it:**
"Kafka guarantees order only within one partition, never across a whole topic. A partition is an append-only log, and each message gets an increasing offset, so a consumer reads it in exactly the order it was written. The partition key decides which partition a message goes to: the producer hashes the key and takes it modulo the partition count. So all messages with the same key, say the same orderId, land in the same partition and are read in order. Different keys can be in different partitions with no order between them, and that is fine because they are unrelated. So choosing the key means choosing what must stay ordered. With no key, messages are spread round robin or sticky, and there is no per-entity order. One more thing: for order to survive producer retries, I enable the idempotent producer."

**Why it's true:**
- Offsets are per partition. "Partition 1, offset 2" identifies one message.
- Without idempotence, a retried batch can land after a later batch, reordering. With `EnableIdempotence = true` the broker uses producer id and sequence numbers to drop duplicates and keep order, up to 5 in-flight requests per connection.
- Different client libraries can hash differently (Java uses murmur2, librdkafka's default partitioner differs *verify*). If services in different languages must agree on partitions, set the partitioner explicitly.
- Changing the partition count changes `hash % N`, so a key can move partitions. See Q9.

```csharp
var config = new ProducerConfig
{
    BootstrapServers = "kafka:9092",
    Acks = Acks.All,
    EnableIdempotence = true          // no duplicates or reordering from retries
};
using var producer = new ProducerBuilder<string, string>(config).Build();
await producer.ProduceAsync("orders", new Message<string, string>
{
    Key = order.Id.ToString(),        // same order -> same partition -> ordered
    Value = JsonSerializer.Serialize(order)
});
```

**Trap:** *"Do I get a total order across the topic?"* → "Only with one partition, which kills parallelism. In practice per-key order is what the business needs."

**More:** [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md) (section 4, Key decides the partition). For the RabbitMQ equivalent see [14_Messaging-Outbox-Saga.md](14_Messaging-Outbox-Saga.md) Q5.

---

## 2. You have 3 partitions and 10 consumers in a group. What happens?

**Say it:**
"Within one consumer group, a partition is assigned to at most one consumer. So with 3 partitions only 3 consumers get work, and the other 7 sit idle. They are not useless, because they act as hot standbys: if one of the active three dies, a rebalance gives its partition to an idle one. But for throughput, the maximum parallelism of a group equals the number of partitions. If I need more parallelism, I need more partitions, or I make each consumer process messages in parallel inside, which is harder because I must keep per-key order and commit offsets correctly. Different consumer groups are independent, so each group still gets every message."

**Why it's true:**
- Same group: work is shared. Different groups: each gets everything (fan-out). Offsets are stored per group per partition in the `__consumer_offsets` topic.
- Idle consumers still cost a connection and take part in rebalances, so do not over-provision.
- In the cloud, autoscale consumers on lag, but cap at the partition count.
- Static group membership (`group.instance.id`) and cooperative rebalancing reduce the disruption when instances restart *verify exact setting names for your client version*.

```csharp
var cfg = new ConsumerConfig
{
    BootstrapServers = "kafka:9092",
    GroupId = "email-service",
    PartitionAssignmentStrategy = PartitionAssignmentStrategy.CooperativeSticky,
    EnableAutoCommit = false
};
```

**Trap:** *"Can two consumers in a group read the same partition for speed?"* → "No. That would break per-partition ordering and offset tracking."

**More:** [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md) (section 5, consumer groups, the checkout counter picture).

---

## 3. Consumer lag is growing. List the causes in the order you would check them.

**Say it:**
"Lag is the gap between the latest offset and the group's committed offset. It grows when consumers are slower than producers, or are not consuming at all. My order: one, are consumers even running and assigned? Check group state and members, because a crash loop or a rebalance storm shows up as lag. Two, did the producer rate jump? A traffic spike is normal, and the answer is capacity. Three, is processing slow? Look at time per message, and the downstream dependency such as a database or an HTTP call. Four, is it one partition or all? One hot partition points at a skewed key or one poisoned message that keeps failing. Five, config: `max.poll.interval.ms` exceeded makes the broker think the consumer is dead and triggers a rebalance loop; too small fetch sizes. Six, commit behaviour, for example committing too rarely. Fix by cause: scale to the partition count, speed up processing, batch writes, fix the skew, or move the poison message aside."

**Why it's true:**
- Check with `kafka-consumer-groups.sh --describe --group X` for per-partition lag. Export lag as a metric (Burrow, kafka-exporter, or your client's stats) and alert on lag growth over time and on age of the oldest unconsumed message, not just a number.
- Rebalance storm: slow handler exceeds `max.poll.interval.ms` (default 5 minutes), group removes the member, partitions move, the new owner is also slow, and so on.
- Lag with low CPU on consumers usually means they wait on a downstream. More consumers will not help if the database is the limit.
- If lag exceeds the retention period, data is deleted before it is read. That is silent data loss, so alert well before.

```csharp
while (!ct.IsCancellationRequested)
{
    var r = consumer.Consume(ct);
    var sw = Stopwatch.StartNew();
    await HandleAsync(r.Message, ct);
    _metrics.RecordProcessing(r.Partition.Value, sw.Elapsed);   // per partition, to spot skew
}
```

**Trap:** *"Lag is flat but high. Is that a problem?"* → "It means a steady delay equal to lag divided by rate. Fine if within the SLA, a problem if not. I alert on time lag, not only count."

**More:** [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md) (sections 4 and 5 trade-offs), [9_Metrics](../../09_Observability/9_Metrics.md), [26_SLO-SLI-And-Alerting](../../09_Observability/26_SLO-SLI-And-Alerting.md). Queue-depth view in RabbitMQ: [14_Messaging-Outbox-Saga.md](14_Messaging-Outbox-Saga.md) Q16.

---

## 4. Offset commit strategies: what duplicates or losses can each cause?

**Say it:**
"The commit decides what happens after a crash. Auto commit commits offsets on a timer in the background, so it can commit a message that I have polled but not finished processing. If I crash then, that message is lost: at-most-once for that message. Manual commit after processing is at-least-once: if I crash after the work but before the commit, I get the message again, a duplicate. Manual commit before processing is at-most-once, and I almost never want it. Committing every message is safest but slow, so I commit in batches or by time, accepting a bounded replay window. For production I use manual commit after processing, with idempotent handlers, which gives effectively-once. For Kafka to Kafka pipelines, transactions can commit the offsets and the output atomically."

**Why it's true:**
- Commit means "next offset to read". Commit `offset + 1`. The .NET `Commit(result)` handles this.
- Rebalances: commit before partitions are revoked, or the new owner reprocesses from the last commit. Cooperative rebalancing shrinks that window.
- Per-message sync commit costs a broker round trip each. Batch commit plus `EnableAutoOffsetStore = false` with store after processing is a good middle path *verify*.
- Out of order completion with parallel handlers: committing a later offset skips earlier unfinished ones. Only commit the highest contiguous completed offset.

```csharp
var cfg = new ConsumerConfig
{
    GroupId = "email-service",
    EnableAutoCommit = false,
    EnableAutoOffsetStore = false,       // I decide when an offset is safe
    AutoOffsetReset = AutoOffsetReset.Earliest
};
// ...
await HandleAsync(r.Message);            // idempotent
consumer.StoreOffset(r);                 // mark safe
if (++count % 100 == 0) consumer.Commit();   // bounded replay: at most 100 messages
```

**Trap:** *"So manual commit gives exactly-once?"* → "No, at-least-once. Exactly-once effect needs an idempotent handler or an atomic write of result and offset."

**More:** [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md) (section 5 sample, section 7 lists commits as not yet covered), idempotent handlers: [14_Messaging-Outbox-Saga.md](14_Messaging-Outbox-Saga.md) Q3, [3_Outbox-Pattern-Duplicate-Events](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md).

---

## 5. Kafka vs RabbitMQ vs a cloud queue: decision rule.

**Say it:**
"My rule: look at the shape of the work. If it is a task done once per message, with routing, per-message retries, delays and a dead letter queue, I use a queue: RabbitMQ if I run my own, or a cloud queue like Azure Service Bus or SQS if I want it managed and do not need much else. If it is a stream of facts that many services read independently, that I want to keep and replay, or the volume is very high, I use Kafka. A cloud queue is the lowest operational cost and is the default when the team is small. Kafka is the most powerful and the most to operate, so I need a real reason: replay, throughput, many consumers of the same stream, or stream processing. Often a company ends up with both: a queue for commands and workflows, Kafka for the event backbone."

**Why it's true:**
- RabbitMQ: smart broker, message deleted after ack, tens of thousands of msg/s per node as a rough order. Kafka: retention-based log, hundreds of thousands to millions per second across a cluster. These numbers depend on hardware and message size, so measure.
- Service Bus gives sessions (ordering per key), duplicate detection, scheduled delivery, dead letter. SQS FIFO gives ordering by message group. Both are managed.
- Kafka weak spots: no per-message retry or delay natively, so you build retry topics. Consumer lag and partition design become your job.
- Choose by capability needed, not by fashion. A system with 20 events a second does not need Kafka.

**Trap:** *"Kafka is faster, so why not use it everywhere?"* → "Speed is not the only axis. Per-message ack, routing, delays and simplicity matter more for task queues."

**More:** [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md) (section 3 table and the real example), [1_MassTransit-RabbitMQ-Topology](../../07_Messaging/1_MassTransit-RabbitMQ-Topology.md). My RabbitMQ choice reasoning: [14_Messaging-Outbox-Saga.md](14_Messaging-Outbox-Saga.md) Q18. Code: [Persistance ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs) (MassTransit on RabbitMQ).

---

## 6. How do you get effectively-once processing with Kafka?

**Say it:**
"I combine three things. On the producer: `acks=all` and the idempotent producer, so retries do not create duplicates or reorder within a partition. On the consumer: commit offsets only after the work is done, so a crash means redelivery, not loss, which is at-least-once. Then I make the processing idempotent: a unique key or a processed-offset table written in the same transaction as the result. For a pure Kafka to Kafka pipeline, I can use Kafka transactions: the producer writes output and the consumed offsets atomically, and downstream consumers use `isolation.level=read_committed`. That is exactly-once inside Kafka. But the moment I write to SQL Server or call an API, I am outside that guarantee, so I fall back to idempotent writes. And on the producing side from my own database, I use an outbox so the event is not lost."

**Why it's true:**
- Idempotent producer dedupes per partition per producer session. It does not dedupe if the app itself sends the same business event twice.
- A handy trick for DB sinks: store `(topic, partition, offset)` with the result in the same SQL transaction, and on restart seek from the stored offset. Then the DB is the source of truth for the position.
- Transactions cost latency and throughput, and need a stable `transactional.id`.
- Also set `min.insync.replicas=2` with replication factor 3, or `acks=all` can still be weak.

```csharp
// DB sink: result and offset commit atomically in SQL Server
await using var tx = await _db.Database.BeginTransactionAsync(ct);
_db.Orders.Add(Map(r.Message));
_db.ConsumedOffsets.Update(new ConsumedOffset(r.Topic, r.Partition.Value, r.Offset.Value));
await _db.SaveChangesAsync(ct);
await tx.CommitAsync(ct);   // on crash, restart seeks to the stored offset + 1
```

**Trap:** *"Kafka says exactly-once. Why do you still need idempotency?"* → "That guarantee covers Kafka to Kafka. External side effects are outside it."

**More:** [14_Messaging-Outbox-Saga.md](14_Messaging-Outbox-Saga.md) Q12 and Q3, [2_Outbox-Pattern](../../07_Messaging/2_Outbox-Pattern.md). Code (the outbox half is real): [ServiceRegistration.cs](../../../../CoreApplication/EC.Persistance/Registrations/ServiceRegistration.cs).

---

## 7. A key is skewed and one partition is overloaded. What do you do?

**Say it:**
"First confirm it with per-partition metrics: one partition has much higher bytes in and consumer lag. A hot key, like one huge tenant or one popular product, sends all its traffic to one partition, and one consumer cannot keep up. Options depend on whether I need order for that key. If I do not need strict per-key order, I salt the key: add a small random suffix, like tenantId plus a number from 0 to 9, so it spreads over several partitions. Consumers then aggregate across salts if needed. If I need order only within a sub-entity, I choose a finer key, for example orderId instead of customerId. If it is one key that really must be ordered, I make that partition's consumer faster: batch, parallelise safely, or move heavy work off to another topic. For a very big tenant, a dedicated topic works. Adding partitions does not fix a single hot key, because the key still maps to one partition."

**Why it's true:**
- Same idea as a hot partition in NoSQL or a hot key in Redis: more servers do not help one key.
- Salting breaks ordering across the salts. Only use it when the consumer can tolerate that.
- A custom partitioner can route known heavy keys to dedicated partitions.
- Also check for a null key by mistake, or a low-cardinality key like country or status.

```csharp
// salt only the known heavy tenants
string KeyFor(Event e) =>
    _heavyTenants.Contains(e.TenantId)
        ? $"{e.TenantId}:{Random.Shared.Next(0, 10)}"
        : e.TenantId.ToString();
```

**Trap:** *"Why not just add more partitions?"* → "A key always hashes to exactly one partition, so one hot key stays hot. More partitions only help spread many keys."

**More:** [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md) (Trade-offs, Hot partition), [10_Redis-Eviction-HotKey-BigKey](../../03_Caching-And-CDN/10_Redis-Eviction-HotKey-BigKey.md), [11_SQL-vs-NoSQL](../../02_Database/11_SQL-vs-NoSQL.md) (section 4 hot partition).

---

## 8. Retention and replay: when is replaying useful and dangerous?

**Say it:**
"Because Kafka keeps messages for the retention period, a consumer group can reset its offset and read old data again. It is useful for three cases: recovering from a consumer bug, where I fix the code and rewind to Monday; onboarding a new service that needs history, with a new consumer group from the start; and rebuilding a read model or search index. It is dangerous when handlers are not idempotent, because replay repeats side effects: duplicate emails, double charges, duplicate notifications. It is also dangerous for load: replaying 7 days at full speed can overwhelm a database or a vendor API, so I throttle. Other risks: schema changes, because old messages have an old shape; and messages from before a business rule change. The data may also be gone: retention is time or size based, and a compacted topic only keeps the latest value per key."

**Why it's true:**
- Safe replay recipe: replay into a separate consumer group and a separate output (a new table or index), then switch over. Disable side effects like email during replay, or guard them with the idempotency key.
- Offsets are per group, so resetting one group does not touch the others.
- Log compaction keeps the last value per key. Good for state topics, wrong for event history.
- Privacy: events with personal data kept for 7 or 30 days may conflict with deletion rules, so check retention against compliance.
- GDPR style deletes on an immutable log are hard. One common approach is encrypting per user and dropping the key.

```bash
kafka-consumer-groups.sh --bootstrap-server kafka:9092 --group recs --topic orders \
  --reset-offsets --to-datetime 2026-11-17T00:00:00.000 --dry-run   # check first, then --execute
```

**Trap:** *"The consumer sends emails. Can I replay it?"* → "Not without guards. I replay with side effects off, or the handler dedupes on a notification key."

**More:** [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md) (sections 2 and 3, consumer bug and new team examples), [27_Event-Sourcing](../../10_Architecture-And-Distributed-Theory/27_Event-Sourcing.md), [3_Outbox-Pattern-Duplicate-Events](../../07_Messaging/3_Outbox-Pattern-Duplicate-Events.md) (replay is a duplicate cause).

---

## 9. 🧠 How do you choose the number of partitions and what happens when you want to change it later?

**Say it:**
"I size partitions from throughput and parallelism, with headroom. Take target throughput and divide by what one partition handles: measure producer and consumer throughput per partition, and use the larger need. Also consider the consumer count I want to scale to, since that is the cap. For example, 50 MB/s target, 10 MB/s per partition measured, gives 5, and if I want up to 12 consumers I would pick 12 or 16. Then I add headroom, because changing later is painful. Kafka can only increase the partition count, never reduce it. And increasing changes `hash(key) % N`, so existing keys can move to another partition, which breaks per-key ordering during the transition and can split a key's history across two partitions. If I need to grow, the safer way is to create a new topic with more partitions, dual write or migrate, drain the old one, and switch the consumers. Too many partitions has costs too: more files and memory on brokers, longer leader election and recovery, and slower rebalances."

**Why it's true:**
- Rough planning heuristics only. Real per-partition throughput depends on message size, compression, acks and disks. Test with your own load.
- Do not guess 1000 partitions "just in case". Every partition has replicas, so total partitions times replication factor load the cluster.
- Choose a count with many divisors (12, 24) so consumer counts spread evenly.
- Consumers that keep state per key (aggregations) must handle the remap when partitions are added.
- Also decide replication factor 3 and `min.insync.replicas` 2 for durability, a separate concern from partition count.

```csharp
// create with intent: partitions for 12 consumers, RF 3
await admin.CreateTopicsAsync(new[]
{
    new TopicSpecification
    {
        Name = "orders", NumPartitions = 12, ReplicationFactor = 3,
        Configs = new() { ["min.insync.replicas"] = "2", ["retention.ms"] = "604800000" }
    }
});
```

**Trap:** *"Just add partitions when lag grows."* → "That helps only if I have idle consumers waiting and many keys. It remaps keys, and does nothing for one hot key or a slow downstream."

**More:** [23_Kafka-Basics](../../07_Messaging/23_Kafka-Basics.md) (section 4 Trade-offs), [16_Database-Sharding](../../02_Database/16_Database-Sharding.md) and [18_Consistent-Hashing](../../02_Database/18_Consistent-Hashing.md) (same resharding pain, and why consistent hashing helps), [24_Back-of-Envelope-Estimation](../../01_Foundations/24_Back-of-Envelope-Estimation.md).

---

### Quick recall
Order is per partition, and the key picks the partition: use the idempotent producer and `acks=all`. Consumers above the partition count sit idle. Lag checks: consumers alive, producer spike, slow processing, one partition, `max.poll.interval.ms`. Auto commit can lose, commit after processing duplicates, so handlers are idempotent. Queue for tasks, Kafka for streams and replay, cloud queue for low ops. Effectively-once: idempotent producer, commit after work, idempotent sink, transactions only inside Kafka. Skew: finer key or salting, more partitions do not fix a hot key. Replay needs idempotent handlers, throttling and schema care. Partitions: throughput divided by per-partition rate, with headroom, only grows, and growing remaps keys.

Next: Topic 16, Estimation, SQL vs NoSQL, Unique IDs.
