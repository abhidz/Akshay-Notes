# Consensus and Leader Election

Light topic: concept only. You will never write consensus code, but you should be able to size a cluster and answer "what if the leader dies?".

## 1. What it is

Run 3 servers holding the same data (for example 3 SQL Server nodes in an Availability Group). Two questions:

1. Who accepts writes? If all three do, data diverges.
2. If the boss dies, who takes over, and how does everyone agree?

- **Leader election:** the servers pick one leader. It handles writes; followers copy from it. If it dies, they elect a new one.
- **Consensus:** the servers agree on one decision (who the leader is, what the next write is) even when some are slow, crashed or cut off.

### Why it is hard: split brain

If the network between the leader and the others breaks, the followers elect a new leader while the old leader keeps accepting writes. Two leaders, data splits. Consensus exists to prevent this.

**Core idea:** a decision counts only when a **majority** agrees.

## 2. Quorum (majority rule)

Quorum = `N / 2 + 1`, rounded down.

| Nodes | Quorum | Failures tolerated |
| --- | --- | --- |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 6 | 4 | 2 |

- Network splits 5 nodes into 3 and 2: the group of 3 has the majority and keeps working; the group of 2 stops accepting writes. Two leaders can never exist.
- 4 nodes tolerate the same 1 failure as 3, so use odd numbers (3 or 5).
- **To survive F failures you need 2F + 1 nodes.**
- 3-node cluster, 2 nodes fail: the survivor cannot elect itself, the cluster is down but consistent. Consensus chooses consistency over availability (CAP).
- Two data centers: a failure can leave a tie, so add a third site or a witness.

## 3. Raft in plain words

Used by etcd, Consul, Kafka KRaft.

Roles: **follower** (default), **candidate** (wants to lead), **leader** (handles writes, sends heartbeats).

Election:

1. Leader sends heartbeats; followers stay quiet.
2. Leader dies, heartbeats stop.
3. A follower waits a random timeout (about 150 to 300 ms), hears nothing, becomes a candidate.
4. It asks others: "vote for me for term 5".
5. Each node gives one vote per term. A majority makes it leader.

- **Term:** counter that increases each election. An old leader returning with term 4 sees term 5 and steps down, so it cannot cause split brain.
- **Random timeout:** stops all followers becoming candidates at once; ties retry with a new random timeout.
- **Writes:** the leader confirms a write only after a majority has it (log replication). If the leader crashes, the data is on a majority and the new leader has it.

## 4. Where it shows up

| Tool | What it agrees on | Typical size |
| --- | --- | --- |
| Kafka (KRaft or ZooKeeper) | Controller and partition leaders | 3 or 5 controllers |
| etcd (Kubernetes) | Cluster state | 3 or 5 nodes |
| Redis Sentinel | Which replica becomes the new primary | at least 3 sentinels |
| SQL Server Availability Groups | Which node is primary | cluster quorum with a witness |

## Interview answer

> "Consensus systems like Raft elect one leader per term with majority votes. A write is committed only after a majority has it, so losing a minority of nodes loses no data, and a partitioned minority cannot elect a second leader. That is why we run 3 or 5 nodes."

For Case Management: SQL Server and Kafka/Redis would run as 3-node clusters in production. We do not build consensus ourselves.
