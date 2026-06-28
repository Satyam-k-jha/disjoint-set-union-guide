# Disjoint Set Union (DSU) / Union-Find

## 📌 Overview

Disjoint Set Union (DSU), also known as **Union-Find**, is a data structure used to efficiently manage a collection of disjoint (non-overlapping) sets.

It supports two primary operations:

- **Find(x):** Determines the representative (parent/root) of the set containing `x`.
- **Union(x, y):** Merges the sets containing `x` and `y`.

With **Path Compression** and **Union by Rank/Size**, both operations run in nearly constant time.

---

## 📖 Why Use DSU?

DSU is useful whenever you need to answer questions like:

- Are two elements in the same group?
- Merge two groups efficiently.
- Maintain connected components in a graph.

It avoids repeatedly traversing graphs, making it extremely efficient for dynamic connectivity problems.

---

## ⚡ Optimizations

### 1. Path Compression

While performing `find(x)`, every visited node is directly connected to the root.

**Benefit**
- Flattens the tree.
- Makes future `find()` operations much faster.

---

### 2. Union by Rank / Size

Always attach the smaller tree under the larger tree.

Two common approaches:

- **Union by Rank** → Uses tree height.
- **Union by Size** → Uses number of nodes.

Both prevent unnecessary tree growth.

---

## ⏱️ Time Complexity

| Operation | Complexity |
|-----------|------------|
| Find | O(α(N)) |
| Union | O(α(N)) |
| Initialization | O(N) |

> `α(N)` is the **Inverse Ackermann Function**, which grows so slowly that it is practically constant for all real-world inputs.

---

## 📦 Space Complexity

```
O(N)
```

---

## 🚀 Applications

- Connected Components
- Cycle Detection in Undirected Graphs
- Kruskal's Minimum Spanning Tree
- Dynamic Connectivity
- Network Connectivity Problems
- Number of Provinces
- Accounts Merge
- Redundant Connection
- Image Processing (Connected Regions)

---

## 💡 Core Operations

### Find

Returns the representative of a set.

```cpp
find(x)
```

---

### Union

Merges two sets if they are different.

```cpp
unionBySize(u, v)
```

---

## ✅ Example

Initially:

```
1   2   3   4   5
```

After:

```
Union(1,2)
Union(2,3)
Union(4,5)
```

Sets become:

```
{1,2,3}

{4,5}
```

Now,

```
Find(1) == Find(3) ✅
Find(2) == Find(5) ❌
```

---

## 🧠 Common Interview Problems

- Number of Connected Components
- Number of Provinces
- Redundant Connection
- Kruskal's Algorithm
- Accounts Merge
- Similar String Groups
- Most Stones Removed with Same Row or Column
- Making A Large Island

---

## 🔑 Key Takeaways

- Efficiently manages disjoint sets.
- Supports fast merging and connectivity queries.
- Path Compression + Union by Rank/Size gives nearly **O(1)** performance.
- One of the most important data structures for graph algorithms.

---

## 📚 References

- CLRS – Introduction to Algorithms
- Competitive Programmer's Handbook
- CP Algorithms (DSU)
