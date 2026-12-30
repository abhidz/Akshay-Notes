# Consistent Hashing — The Ring Solution (Mechanics, Worked Example)

Companion to [18_Consistent-Hashing.md](18_Consistent-Hashing.md) (the problem). Concept only, no code.

---

## The core change

Stop using `% N` (which depends on the *total count* of servers) entirely. Instead, place both servers and keys as fixed points on a conceptual **ring** (0 to some max value), and assign each key to the **next server clockwise** from it.

**The rule to memorize:** a key belongs to the **first server you hit walking clockwise** from the key's own position.

## Worked example with a simple clock face (0 to 100)

**Setup — 3 servers placed at fixed spots:**

| Server | Position |
|---|---|
| A | 10 |
| B | 40 |
| C | 70 |

**4 keys, with made-up positions:**

| Key | Position | Walk clockwise from here... | Lands on |
|---|---|---|---|
| Key1 | 15 | 15 → 40 (first server found) | **B** |
| Key2 | 45 | 45 → 70 (first server found) | **C** |
| Key3 | 75 | 75 → wrap around → 10 (first server found) | **A** |
| Key4 | 95 | 95 → wrap around → 10 (first server found) | **A** |

No math beyond "walk forward, stop at the first server."

### Now add a 4th server, D, at position 50

| Key | Position | Still lands on | Changed? |
|---|---|---|---|
| Key1 | 15 | B (40) | No change |
| Key2 | 45 | **D (50)** — D is now closer than C | **Changed** |
| Key3 | 75 | A (10, wrap) | No change |
| Key4 | 95 | A (10, wrap) | No change |

**Only Key2 moved.** D landed *between* Key2 (45) and where Key2 used to go (C at 70), so D intercepts Key2 on its way to C. Every other key's path to its server wasn't interrupted by D at all, so they're untouched.

**The whole trick:** adding a server only steals keys from the *one* gap right before it — everyone else keeps walking to the same server as before, completely unaffected. Compare to `% N`: instead of "everything remaps," it's "only the keys in this one small gap remap." Going from N to N+1 servers moves roughly `1/N` of the keys, not nearly all of them.

## Tying back to the `hash("V")` example

With `% N`, 23's ("V"'s) owner depended on N (5 vs 6) — that's what caused the break. With the ring, 23's position is fixed forever. Its owner is "whichever server sits at the next position clockwise." Adding a 6th server doesn't change where 23 sits on the ring, and doesn't change the existing servers' positions either — only the small slice of keys between the new server's position and the previous server gets reassigned.

## Why the ring size (the "fixed number") doesn't reintroduce the same problem

The ring size (e.g., 0-100 in the toy example, or 0 to 2³²/2⁶⁴ in real systems) is **independent of server count** — that's the whole point. `hash(key) % FixedRingSize` gives a **position on the ring**, and that position never shifts when servers are added/removed, unlike `% N` where N constantly changes.

**Important subtlety:** that fixed-number math only gives a **position**, not the server directly. You don't stop at `hash(key) % 100 = some position` and call it done — there's still one more step: **find the nearest server clockwise from that position**. Servers also get placed on that *same* fixed ring (via their own hash), and a key's owner = whichever server sits next after it:

```
hash(key) % FixedRingSize  →  a position on the ring (never changes)
   then: walk clockwise     →  find the nearest server       (this is what can change, but only locally)
```

If the fixed number were instead treated as a direct server index (i.e., just doing `hash(key) % 100` and calling that the server), you'd be back to the original problem — it's just a differently-named N, and you'd be stuck or wasting slots if real server count ever differs from 100. The ring avoids this by **never using the fixed number as a server count — only as a position scale**, with actual server assignment done by the separate "nearest neighbor" lookup.

**What if real server count exceeds the fixed number?** In practice, this never happens — production systems use a hash space so astronomically large (the output range of a real hash function like SHA-1/MD5, e.g. 0 to 2³² or 2⁶⁴) that no realistic number of servers (even with 100-200 virtual nodes each) could ever come close to running out of room. The "100" in the toy example above was only small for teaching clarity.

## Virtual nodes (practical detail)

A single server placed once on the ring would get an unpredictable, possibly unfair slice of the ring (depends on luck of hash placement). Real systems hash each physical server onto the ring **100-200 times** (virtual nodes) — this spreads each server's "territory" evenly around the ring instead of one unlucky contiguous chunk.

## Where you'd actually see this

Distributed caches (Memcached, Redis Cluster), DynamoDB, Cassandra, load balancers doing "sticky" routing — anywhere you need to add/remove nodes without a full data reshuffle.
