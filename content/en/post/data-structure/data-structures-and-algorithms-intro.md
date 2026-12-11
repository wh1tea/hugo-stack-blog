---
title: "Data Structures: Complexity Analysis and the Core Structures"
slug: data-structures-and-algorithms-intro
date: 2026-07-15
description: A problem-driven tour of complexity analysis and the defining traits of arrays, linked lists, stacks, queues, hash tables, trees, and graphs.
tags:
  - algorithm
  - data-structure
categories:
  - data-structure
---

Every data structure exists to solve a particular problem: arrays give random access over contiguous memory, linked lists give cheap insertion, trees express hierarchy. Understanding why a structure exists matters more than memorising its cost. This post follows that thread through complexity analysis and the core structures, as a starting framework.

## Complexity analysis

Big O notation describes how running time or extra space grows with input size. Constants and lower-order terms are dropped; only the fastest-growing part survives.

### Time complexity

| Complexity | Name           | Example                          |
| ---------- | -------------- | -------------------------------- |
| O(1)       | Constant       | Random access in an array        |
| O(log n)   | Logarithmic    | Binary search                    |
| O(n)       | Linear         | Iterating an array               |
| O(n log n) | Linearithmic   | Merge sort, quicksort            |
| O(n²)      | Quadratic      | Bubble sort, nested loops        |
| O(2ⁿ)      | Exponential    | Naive recursive Fibonacci        |
| O(n!)      | Factorial      | Brute-force travelling salesman  |

Two rules do most of the work: the addition rule keeps the dominant term when blocks run in sequence, and the multiplication rule multiplies the complexities of nested loops.

### Space complexity

Space complexity measures the extra storage used at runtime: sorting in place is O(1), merge sort needs an auxiliary array and is O(n), a two-dimensional helper array is O(n²). Time and space trade off against each other — caching buys time with space, and memory-constrained environments make the opposite trade.

## Classifying data structures

### Logical structure

Logical structure describes how elements relate to one another.

Linear structures arrange elements one to one:

| Structure       | Traits                                              | Common operations          |
| --------------- | --------------------------------------------------- | -------------------------- |
| **Array**       | Contiguous memory, O(1) random access, O(n) insert/delete | Traverse, update, sort |
| **Linked list** | Scattered memory, O(n) access, O(1) insert/delete   | Traverse, reverse, merge   |
| **Stack**       | Last in, first out (LIFO)                           | Push, pop, peek            |
| **Queue**       | First in, first out (FIFO)                          | Enqueue, dequeue, front    |

Non-linear structures arrange elements one to many or many to many: trees and heaps express hierarchy, hash tables map keys to values, and graphs consist of vertices and edges describing a network.

### Physical storage

Every data structure is ultimately an array, a linked list, or a combination of the two:

| Data structure | Possible implementations                        |
| -------------- | ----------------------------------------------- |
| Stack          | Array (sequential) / linked list (linked)       |
| Queue          | Array (circular) / linked list (linked)         |
| Hash table     | Array + linked lists (separate chaining)        |
| Tree / heap    | Array (binary heap), linked nodes (binary tree) |
| Graph          | Array (adjacency matrix) / linked lists (adjacency list) |

An array's length is fixed at initialisation, which makes it a static structure; a linked list adjusts its length at runtime and is dynamic. Arrays can grow by reallocating memory, so they retain some dynamism.

## The core structures

### Array

Contiguous memory, every element the same size. Random access is O(1); insertion and deletion must shift elements and cost O(n). Dynamic arrays (C++ `vector`, Java `ArrayList`) grow automatically. Used for indexed lookup and matrix arithmetic, and as the substrate for other structures.

### Linked list

Nodes chained by pointers, memory scattered. Given a position, insertion and deletion are O(1); lookup by index is O(n). Variants include singly linked, doubly linked, and circular lists. Used in LRU caches, hash table chaining, and the FAT filesystem.

### Stack

Last in, first out, with operations restricted to one end. The core operations are push, pop, and top. Used for the call stack, bracket matching, expression evaluation, and browser history.

### Queue

First in, first out: enqueue at the tail, dequeue from the head. Variants include the circular queue (which avoids the false-overflow problem), the deque, and the priority queue (heap-based). Used in BFS, message queues, and task scheduling.

### Hash table

A hash function maps a key to an array index, giving near-O(1) lookup. Collisions are handled by separate chaining, open addressing, or rehashing. The load factor crossing a threshold triggers a resize. Used in database indexes, caches, and dictionary implementations.

### Tree

A hierarchical structure where each node has a parent and some number of children. A binary tree allows at most two children per node; a binary search tree keeps left < root < right, so an in-order traversal yields sorted output; AVL and red-black trees are self-balancing BSTs guaranteeing O(log n) worst case; heaps come in max-heap and min-heap flavours and back priority queues. Traversals are pre-order, in-order, post-order, and level-order.

### Graph

Vertices joined by edges, either directed or undirected, weighted or unweighted. Dense graphs use an adjacency matrix, sparse graphs an adjacency list. Classic algorithms include DFS/BFS, shortest paths (Dijkstra, Bellman-Ford, Floyd), minimum spanning trees (Kruskal, Prim), and topological sort (Kahn's algorithm or DFS post-order).

## A learning path

1. **Foundations** (1–2 weeks): complexity analysis; the operations of arrays, linked lists, stacks, and queues.
2. **Core** (3–6 weeks): hash tables, two pointers, sliding windows; binary tree traversal and recursion, heaps and priority queues; quicksort, merge sort, heapsort.
3. **Advanced** (7–10 weeks): dynamic programming, backtracking, greedy algorithms; graph fundamentals; union-find, tries, segment trees.

Start from familiar situations — looking something up in a dictionary (hashing or binary search), sorting a hand of cards (insertion sort), making change (greedy or dynamic programming) — and understand the problem before writing any code.

## Conclusion

Complexity analysis is the objective yardstick for comparing algorithms, and arrays and linked lists are the two foundations everything else is built from. Linear structures emphasise ordered operations; non-linear structures handle richer mappings and relationships. Learning with a problem in hand builds lasting recall far better than memorising the cost tables.

## References

- [Hash tables: collisions, load factor, resizing](hash-table.md): collisions and growth in practice
- [Why array indexes start at zero](why-array-index-starts-at-zero.md): where the address arithmetic comes from
