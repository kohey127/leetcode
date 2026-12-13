# LeetCode 347. Top K Frequent Elements (Medium)

https://leetcode.com/problems/top-k-frequent-elements/

## 覚える範囲

| 解き方 | 区分 | 理由 |
|---|---|---|
| Map で数える → 回数で sort（I - Implement A） | ✅ 今覚える | 面接で最初に書く。O(n log n) |
| Map で数える → Bucket Sort（I - Implement B） | ✅ 今覚える | Follow up「O(n log n) より速く」の答え。O(n) |
| Min Heap で上位 k 個だけ残す | 💬 口で言えればいい | O(n log k)。"Any other way?" と聞かれたら答える |

どちらも①は同じ。違うのは②の「上から k 個を取る」方法だけ。

```
① 数える:   count.set(x, (count.get(x) ?? 0) + 1)       ← SetAndMap.md の定番
② 上から k 個:
   A. sort    … 回数の多い順に並べて、前から k 個
   B. bucket  … 「回数 → 数字のリスト」の棚を作って、上の棚から k 個
```

## U - Understand（問題の理解）

- **What**: Find the k numbers that show up the most.
- **Input**: An array `nums` and a number `k`.
- **Output**: The k most frequent numbers. Any order is OK.

**Key insight**: We care about **how many times** each number shows up. Not where.

```
nums = [1, 1, 1, 2, 2, 3],  k = 2

   1 → ●●●   3 times
   2 → ●●    2 times
   3 → ●     1 time
               top 2 → [1, 2]
```

**Clarifying Questions:**
- "Let me clarify — can the answer be in any order?" → Yes.
- "What if two numbers have the same count at the edge?" → It does not happen. The answer is unique.
- "Can the numbers be negative?" → Yes. `-10^4 <= nums[i]`.
- "Is k always valid?" → Yes. `1 <= k <=` number of different numbers.

**Constraints:**
- 1 <= nums.length <= 10^5
- -10^4 <= nums[i] <= 10^4
- k is between 1 and the number of different numbers
- The answer is unique

**Test Cases:**

1. **Happy Path**: `[1,1,1,2,2,3], k=2` → `[1,2]`
2. **Happy Path (mixed order)**: `[1,2,1,2,1,2,3,1,3,2], k=2` → `[1,2]`
   ```
   1 → 4 times, 2 → 4 times, 3 → 2 times
   ```
3. **Edge Case (length 1)**: `[1], k=1` → `[1]`
4. **Edge Case (negative)**: `[-1,-1,2], k=1` → `[-1]`
5. **Edge Case (k = all)**: `[4,5,6], k=3` → `[4,5,6]`
6. **Constraint (n = 10^5)**: O(n log n) is OK. The follow up asks for **better** than O(n log n) → Bucket Sort.

## M - Match（パターンマッチ）

**Pattern: Hash Map (count) + Sort / Bucket Sort**

"I need to know how many times each number shows up. I think we can use a hash map to count."

Step ① is always the same. It turns the array into a count list.

```
nums = [1, 1, 1, 2, 2, 3]

count = { 1 → 3, 2 → 2, 3 → 1 }
```

Then step ②: "Which numbers have the biggest counts?"

| | A. Sort | B. Bucket Sort |
|---|---|---|
| Idea | Sort by count, big to small | Put each number on a shelf by its count |
| Time | O(n log n) | O(n) |
| When | First answer | Follow up: "Can you do better?" |

**Bucket Sort のイメージ — 回数ごとの棚**

```
shelf (index = count)
  6 │
  5 │
  4 │
  3 │ 1         ← 3 times
  2 │ 2         ← 2 times
  1 │ 3         ← 1 time
  0 │
     → take from the top shelf down, until we have k numbers
```

Why does the shelf only need `n + 1` rows? A number can show up **at most n times**. So the counts go from 0 to n.

## P - Plan（プラン立て）

"First, I will count each number with a hash map.
Then, I need the k numbers with the biggest counts.
The easy way is to sort by count. That is O(n log n).
For the follow up, I can use bucket sort. I make n + 1 buckets. Bucket i holds the numbers that show up i times. Then I go from the top bucket down, and stop when I have k numbers."

```mermaid
flowchart TD
    A[Count each number with a Map] --> B[Make buckets 0..n]
    B --> C[Put each number in bucket = its count]
    C --> D[i = n]
    D --> E{result has k numbers?}
    E -->|Yes| H[Return result]
    E -->|No| F[Add all numbers in bucket i to result]
    F --> G[i--]
    G --> E
```

**Pseudocode (B. Bucket Sort):**

```typescript
// 1. count = new Map()
//    for each x in nums: count[x] += 1
// 2. buckets = n + 1 empty lists
//    for each (num, c) in count: buckets[c].push(num)
// 3. result = []
//    for i from n down to 1:
//        add every number in buckets[i] to result
//        if result has k numbers: return result
```

## I - Implement（実装）

### A. Map + sort（最初に書く）

```typescript
function topKFrequent(nums: number[], k: number): number[] {
    // ① count
    const count = new Map<number, number>();
    for (const x of nums) {
        count.set(x, (count.get(x) ?? 0) + 1);
    }

    // ② sort by count, big to small, then take k
    return [...count.entries()]          // [[1, 3], [2, 2], [3, 1]]
        .sort((a, b) => b[1] - a[1])     // big count first
        .slice(0, k)                     // first k pairs
        .map(([num]) => num);            // keep only the number
}
```

- `count.entries()` gives `[number, count]` pairs.
- `b[1] - a[1]` — compare by **count** (`[1]`), big first.

### B. Map + Bucket Sort（Follow up の答え）

```typescript
function topKFrequent(nums: number[], k: number): number[] {
    // ① count
    const count = new Map<number, number>();
    for (const x of nums) {
        count.set(x, (count.get(x) ?? 0) + 1);
    }

    // ② buckets[c] = numbers that show up c times
    const buckets: number[][] = Array.from({ length: nums.length + 1 }, () => []);
    for (const [num, c] of count) {
        buckets[c].push(num);
    }

    // ③ take from the top bucket down
    const result: number[] = [];
    for (let i = nums.length; i >= 1; i--) {
        for (const num of buckets[i]) {
            result.push(num);
            if (result.length === k) return result;
        }
    }
    return result;
}
```

- `Array.from({ length: n + 1 }, () => [])` — make `n + 1` **different** empty lists.

⚠️ `new Array(n + 1).fill([])` is a trap. Every shelf becomes the **same** list.

```
fill([]):        buckets[1] ─┐
                 buckets[2] ─┼─→ [ ] ← one list shared by all
                 buckets[3] ─┘

Array.from(...): buckets[1] → [ ]
                 buckets[2] → [ ]   ← each has its own list
                 buckets[3] → [ ]
```

### Alternative: Min Heap 💬 口で言えればいい

"Any other way?" と聞かれたら:

"I can use a min heap of size k. I push each number with its count. If the heap gets bigger than k, I pop the smallest. At the end, the heap has the top k. This is O(n log k)."

It is good when k is much smaller than n. (Heap の使い方は [LastStoneWeight](../Heap/LastStoneWeight_solution.md) を参照)

## R - Review（振り返り）

**Test 1: `[1,1,1,2,2,3], k=2` → expected `[1,2]`**

① Count:

| Step | x | count |
|------|---|---|
| 1 | 1 | { 1→**1** } |
| 2 | 1 | { 1→**2** } |
| 3 | 1 | { 1→**3** } |
| 4 | 2 | { 1→3, 2→**1** } |
| 5 | 2 | { 1→3, 2→**2** } |
| 6 | 3 | { 1→3, 2→2, 3→**1** } |

② A. Sort:

| Step | Action | Value |
|------|---|---|
| 1 | entries | `[[1,3], [2,2], [3,1]]` |
| 2 | sort by count, big first | `[[1,3], [2,2], [3,1]]` |
| 3 | slice(0, 2) | `[[1,3], [2,2]]` |
| 4 | map → number | **`[1, 2]`** ✓ |

② B. Bucket Sort (n = 6 → buckets 0..6):

| Step | Action | buckets (only non-empty) |
|------|---|---|
| 1 | 1 has count 3 | `[3]: [**1**]` |
| 2 | 2 has count 2 | `[3]: [1], [2]: [**2**]` |
| 3 | 3 has count 1 | `[3]: [1], [2]: [2], [1]: [**3**]` |

| Step | i | buckets[i] | result | length === k? |
|------|---|---|---|---|
| 1 | 6 | `[]` | `[]` | |
| 2 | 5 | `[]` | `[]` | |
| 3 | 4 | `[]` | `[]` | |
| 4 | 3 | `[1]` | `[**1**]` | 1 ≠ 2 |
| 5 | 2 | `[2]` | `[1, **2**]` | 2 = 2 ✓ return |

Return **`[1, 2]`** ✓

**Test 4: `[-1,-1,2], k=1` → expected `[-1]`**

count = `{ -1→2, 2→1 }` → buckets `[2]: [-1], [1]: [2]`
i = 3: empty → i = 2: push -1 → length 1 = k → return **`[-1]`** ✓

Negative numbers are fine. They are **keys** in the Map. They never become an index. Only the **count** is an index.

## E - Evaluate（評価）

**A. Map + sort**
- **Time: O(n log n)** — count is O(n). Sort is up to O(n log n) (when all numbers are different).
- **Space: O(n)** — the Map and the pairs.

**B. Map + Bucket Sort**
- **Time: O(n)** — count O(n) + put in buckets O(n) + go down the buckets O(n).
- **Space: O(n)** — the Map and n + 1 buckets.

"The bucket sort way is O of n time and O of n space. It is faster than sorting, because the count can never be bigger than n."

| | Sort | Bucket Sort | Min Heap |
|---|---|---|---|
| Time | O(n log n) | **O(n)** | O(n log k) |
| Space | O(n) | O(n) | O(n) (Map) + O(k) |
| Easy to write | Yes | A little longer | Need a heap |
| Follow up OK | ✗ | ✓ | ✓ (if k < n) |

## WHEN TO USE WHICH

**Q: Sort or Bucket Sort?**
A: Say sort first. It is short and clear. When they ask "Can you do better than n log n?", switch to bucket sort.

**Q: When does Bucket Sort work?**
A: When the values you sort by are **small whole numbers** with a known max. Here the count is between 1 and n. So n + 1 buckets is enough.

**Q: When is a heap better?**
A: When k is very small and n is huge. Or when the numbers come one by one (a stream) and you cannot see them all first.

## COMMON INTERVIEW QUESTIONS

**Q: "Why n + 1 buckets?"**
A: "A number can show up at most n times. So the count is from 0 to n. That is n + 1 buckets."

**Q: "What if two numbers have the same count at the edge?"**
A: "The problem says the answer is unique. If not, I would ask which one to return."

**Q: "Can the Map get big?"**
A: "Yes, up to n keys if all numbers are different. So space is O of n."

## RELATED PROBLEMS

- 692. Top K Frequent Words (Medium) — same, but words, and ties sorted by letter
- 451. Sort Characters By Frequency (Medium) — count, then bucket sort
- 215. Kth Largest Element in an Array (Medium) — heap of size k
- 1. Two Sum (Easy) — Map as "value → index"

## HOW TO READ CODE ALOUD

| Code | How to say it |
|---|---|
| `count.set(x, (count.get(x) ?? 0) + 1)` | "set x to its count plus one, or one if it is new" |
| `[...count.entries()]` | "spread the entries into an array" |
| `.sort((a, b) => b[1] - a[1])` | "sort by count, big first" |
| `.slice(0, k)` | "slice from zero to k" / "take the first k" |
| `.map(([num]) => num)` | "map each pair to its number" |
| `buckets[c].push(num)` | "push num into bucket c" |
| O(n log k) | "O of n log k" |

**Example script:**

"Let me walk through this with an example. nums is 1, 1, 1, 2, 2, 3, and k is 2.
First, I count. 1 shows up three times, 2 shows up two times, 3 shows up one time.
Then I make buckets from 0 to 6. I put 1 in bucket 3, 2 in bucket 2, and 3 in bucket 1.
I go from the top bucket down. Buckets 6, 5, and 4 are empty.
Bucket 3 has 1. I add it. Bucket 2 has 2. I add it.
Now I have two numbers. That is k, so I stop. The answer is 1 and 2."
