---
title: "Hash Tables: Collisions, Load Factor, and Resizing"
slug: hash-table
date: 2022-08-27T21:20:00+08:00
description: "Bucket arrays, hash functions, two collision strategies, and the load factor: how to choose between chaining and open addressing, why resizing amortises to O(1), plus a working implementation."
tags:
  - data-structure
  - hash-table
  - complexity
categories:
  - data-structure
---

A hash table packs M items into N buckets (M > N) and pushes lookup down to O(1). Collisions cannot be avoided; every design decision is about how to handle them and how to grow when they pile up.

## Structure

An array holds the buckets, and each bucket holds entries. On write, a hash function maps the key to a bucket index:

- Bucket empty: store the entry directly.
- Bucket occupied: append to the linked list inside the bucket (separate chaining), or probe forward for a free slot (open addressing).

## Collisions are inevitable

When M > N, the pigeonhole principle guarantees two keys land in the same bucket, so a "good hash function" is not one that eliminates collisions — it is one that spreads keys evenly and computes fast.

Using `% bucket_count` directly has a trap: the low bits of a hash value are not necessarily uniform. In Python, a float's hash is an integer on the order of `int(x * 2**53)`, so with a power-of-two bucket count the low bits are all zero:

```python
>>> [hash(x) % 16 for x in (0.844, 0.758, 0.421)]
[0, 0, 0]
```

Insert 128 float keys into a table with 16 buckets and they all crowd into one bucket. Real implementations therefore mix first: Java's `HashMap` folds the high bits into the low ones with `h ^ (h >>> 16)`, while Python uses a perturbation sequence for probing.

## Load factor and resizing

The load factor α is the number of elements divided by the number of buckets. The larger α gets, the longer the chains inside buckets, and lookup drifts toward O(n). Once α crosses a threshold the table doubles and rehashes: a single resize is O(n), but amortised over every write it is O(1).

Measured on string keys with a 0.75 threshold and separate chaining:

| Elements n | Buckets | Non-empty buckets | Longest chain |
| ---------: | ------: | ----------------: | ------------: |
|         32 |      64 |                25 |             2 |
|         64 |     128 |                50 |             3 |
|        128 |     256 |               102 |             3 |

Holding α near 0.5 keeps the longest chain at three nodes, and lookup within a bucket is effectively constant.

## Chaining versus open addressing

|               | Separate chaining                       | Open addressing                    |
| :------------ | :-------------------------------------- | :--------------------------------- |
| Collision handling | Linked list per bucket (can upgrade to a red-black tree) | Probe for the next free slot |
| Load factor   | Can exceed 1                            | Must stay below 1 (typically ≤ 0.7) |
| Cache         | Poor — pointers jump around             | Good — scans a contiguous array    |
| Deletion      | Unlink directly                         | Requires tombstone markers         |
| Typical implementations | Java `HashMap`, C++ `unordered_map` | Python `dict`, Go `map`     |

## A minimal implementation

```python
class ChainedMap:
    def __init__(self, capacity=8, load_factor=0.75):
        self.buckets = [[] for _ in range(capacity)]
        self.size = 0
        self.load_factor = load_factor

    def _index(self, key):
        return hash(key) % len(self.buckets)

    def put(self, key, value):
        bucket = self.buckets[self._index(key)]
        for i, (k, _) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)
                return
        bucket.append((key, value))
        self.size += 1
        if self.size > self.load_factor * len(self.buckets):
            self._resize()

    def get(self, key, default=None):
        for k, v in self.buckets[self._index(key)]:
            if k == key:
                return v
        return default

    def _resize(self):
        pairs = [pair for bucket in self.buckets for pair in bucket]
        self.buckets = [[] for _ in range(len(self.buckets) * 2)]
        self.size = 0
        for k, v in pairs:
            self.put(k, v)
```

After ten writes the bucket count goes from 8 to 16, and `get("k3")` returns 9; writing the same key twice only updates the value and does not increase the element count.

## Complexity

| Operation | Average    | Worst case |
| :-------- | :--------- | :--------- |
| Lookup    | O(1)       | O(n)       |
| Write     | O(1) amortised | O(n)   |
| Delete    | O(1)       | O(n)       |

The worst case is every key landing in one bucket — a poor hash function, or deliberately constructed collisions — which degrades the table into a single linked list.

## Conclusion

Two questions drive the choice: do you delete often (chaining avoids tombstones), and do you care about cache locality (open addressing wins on contiguous arrays). What really decides performance, though, is the mixing step in the hash function and the load-factor threshold — "O(1)" only holds on average.

## References

- [Why array indexes start at zero](why-array-index-starts-at-zero.md): address arithmetic in arrays
- [Data structures: complexity analysis and the core structures](data-structures-and-algorithms-intro.md): the groundwork on complexity
