---
title: A Reading of Google's Three Papers
slug: google-three-papers
date: 2021-09-10T22:48:00+08:00
description: "What GFS, MapReduce and Bigtable each solve: chunks and a stateless master, map-shuffle-reduce, and a sparse table sorted by row key, with links to the originals and their open-source descendants."
tags:
  - gfs
  - mapreduce
  - bigtable
  - big-data
categories:
  - distributed-system
---

The three papers tackle storage, computation and structured queries over large datasets. Stacked together they make a complete distributed data platform: this post is about where the boundaries lie, what failure assumptions each one makes, and what the open-source equivalents look like today.

## How the three divide the work

GFS stores streams of bytes, MapReduce runs batch computation over those bytes, and Bigtable provides a table indexed by row key on top of GFS. The dependency runs Bigtable → GFS; MapReduce reads its input from GFS and writes its output back to it, and it can also read Bigtable directly.

![relationship between GFS, MapReduce and Bigtable](GFS-MapReduce-Bigtable.png)

## GFS: assume the machines break

The design premises come from the paper's first section: cheap commodity hardware, with component failure treated as normal rather than exceptional; large files dominate, typically over 100 MB, while multi-GB files must still be handled efficiently; the workload is mostly large sequential reads, small random reads and large appends; throughput matters more than latency[^1].

The architecture has only three roles:

| Role        | Responsibility                                                    |
| :---------- | :---------------------------------------------------------------- |
| master      | Namespace, access control, file-to-chunk mapping, chunk locations; stores no data |
| chunkserver | Stores chunks on local disk, serves reads and writes by handle and byte range |
| client      | Fetches metadata from the master, reads and writes data directly to chunkservers |

Files are split into fixed-size chunks (64 MB by default), and the master assigns each one a globally unique 64-bit handle at creation time, replicated three times by default.

![GFS architecture](GFS-architecture.png)

A read is "ask for directions once, then go straight there":

1. The client computes the index and byte range from the chunk size and sends the filename and index to the master.
2. The master returns the chunk handle and the replica locations.
3. The client picks the nearest chunkserver and reads by handle and offset.

Writes do not pass through the master chunk by chunk. A lease grants primary status to one chunkserver, and data is pushed along the replica chain as a pipeline; the paper's write flow covers the details[^2].

![GFS write flow](GFS-write-flow.png)

Snapshots are implemented with reference counting plus copy-on-write, which makes them instantaneous and non-disruptive to writes in flight. They are used to branch large datasets or to leave a rollback point before an experimental operation. A snapshot records the state at one instant; a backup is a separate full copy — neither substitutes for the other[^3].

## MapReduce: move the computation next to the data

The programming model has two functions: `map(k1, v1)` emits a set of intermediate key-value pairs, and `reduce(k2, list(v2))` merges all values for one key into a result[^4].

At execution time the master assigns M map tasks and R reduce tasks: each map task reads a shard from GFS and writes intermediate results to local disk, partitioned by a hash of the key; each reduce task pulls its partition over RPC, sorts by key, reduces, and writes the result back to GFS. Intermediate results land on local disk rather than in GFS, which saves the network cost of three replicas.

Fault tolerance works by re-running: if a worker dies, its completed map tasks must be re-executed because the intermediate output was local, while reduce tasks simply restart, committing output with an atomic rename so no half-finished file is ever visible. Stragglers are covered by backup tasks — when one task is clearly slower than the rest of its shard, a duplicate is started and whichever finishes first wins.

## Bigtable: a sparse, distributed, sorted multidimensional map

The data model is a three-dimensional index: row key, column family (with qualifiers beneath it), and timestamp. Row keys are sorted lexicographically, reads and writes within a single row are atomic, and the data is sparse — empty cells consume no space.

For storage, a table is split by row into tablets; a tablet's SSTables and commit log live in GFS, while metadata and locking go to Chubby. The in-memory memtable is flushed into immutable SSTables, and compaction runs in the background.

It inspired HBase and Cassandra; the latter borrowed the data model, SSTables and the write-ahead log[^5].

## Conclusion

One sentence captures the division of labour: GFS answers "how do we store something this big", MapReduce answers "how do we compute over this much", and Bigtable answers "how do we query something this messy". The open-source descendants today are HDFS, Hadoop MapReduce (the engine has largely been replaced by Spark, though the programming model survives) and HBase / Cassandra.

## References

- [Container basics: from LXC to Docker to Kubernetes](../../tutorial/understanding-containers-docker.md): from single-machine containers to cluster scheduling
- [Data structures: complexity analysis and the core structures](../../data-structure/data-structures-and-algorithms-intro.md): the groundwork you need before reading the papers

[^1]: [The Google File System](https://static.googleusercontent.com/media/research.google.com/en//archive/gfs-sosp2003.pdf)

[^2]: [Massive Information processing - Concurrency and Fault-Tolerance: The Google Approach](https://cis.temple.edu/~giorgio/cis307/readings/MapReduce/MapReduce.html)

[^3]: [What is the difference between a snapshot and a backup?](https://www.zhihu.com/question/20374919/answer/499376887)

[^4]: [MapReduce: Simplified Data Processing on Large Clusters](https://research.google.com/archive/mapreduce-osdi04.pdf)

[^5]: [Bigtable: A Distributed Storage System for Structured Data](https://research.google.com/archive/bigtable-osdi06.pdf)
