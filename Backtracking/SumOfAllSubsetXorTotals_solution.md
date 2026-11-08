# LeetCode 1863. Sum of All Subset XOR Totals (Easy)

https://leetcode.com/problems/sum-of-all-subset-xor-totals/

## 覚える範囲

| 解き方 | 区分 | 理由 |
|---|---|---|
| Backtracking（take / skip の再帰）（I - Implement） | ✅ 今覚える | 「全部の部分集合を作る」の基本形。78. Subsets など他の問題でもそのまま使う |
| Bitmask で全部の部分集合を回す（Alternative） | 💬 口で言えればいい | 「2^n 通りを数字 0 〜 2^n − 1 で表す」と言えれば十分 |
| OR × 2^(n−1) の一行解（VARIATIONS） | 🔜 後で | 速いが、面接でその場で思いつく必要はない。出てきたら「知ってる」と言える程度 |

## U - Understand（問題の理解）

- **What**: Make every subset. XOR each one. Add them all up.
- **Input**: An array `nums`
- **Output**: The sum of the XOR of every subset

**XOR (`^`) を先に1つだけ。** 2進数で、桁ごとに「同じ → 0、違う → 1」。

```
  1 = 0 1
  3 = 1 1
  ─────────
1^3 = 1 0  = 2      (右の桁: 1と1 同じ → 0 / 左の桁: 0と1 違う → 1)
```

空の部分集合の XOR は 0。

**Key insight**: n 個の数字から作れる部分集合は **2^n 個**。各数字を「入れる / 入れない」の2択で決めるから。

```
nums = [1, 3]

 1 を入れる？  3 を入れる？   subset   XOR
    yes          yes        [1,3]    1^3 = 2
    yes          no         [1]      1
    no           yes        [3]      3
    no           no         []       0
                                     ───
                                     sum = 6
```

**Clarifying Questions:**
- "Let me clarify — does the empty subset count?" → Yes. Its XOR is 0.
- "If two numbers are the same, do I count both subsets?" → Yes. Count each one.
- "Is the array small?" → Yes. At most 12 numbers. 2^12 = 4096 subsets. Checking all is fine.

**Constraints:**
- 1 <= nums.length <= 12
- 1 <= nums[i] <= 20

**Test Cases:**

1. **Happy Path**: `[1,3]` → `6`
2. **Happy Path (bigger)**: `[5,1,6]` → `28`
3. **Edge Case (one number)**: `[7]` → `7` (subsets: `[]` → 0, `[7]` → 7)
4. **Constraint (max size)**: twelve `20`s → `40960` (4096 subsets. Still fast.)

## M - Match（パターンマッチ）

**Pattern: Backtracking (make every subset)**

"I need to look at every subset. I think we can use backtracking. For each number, I choose: take it, or skip it."

Think of a road with forks. At each number, the road splits in two.

```
                   start (xor=0)
                 /              \
          take 1                  skip 1
         (xor=1)                  (xor=0)
         /      \                 /      \
    take 3     skip 3        take 3     skip 3
   (xor=2)    (xor=1)       (xor=3)    (xor=0)
      ↓          ↓             ↓          ↓
      2          1             3          0     → sum = 6
```

Why this pattern?
- The problem says "every subset". Every subset = every path in this tree.
- n <= 12. So 2^12 = 4096 paths. Small enough.

## P - Plan（プラン立て）

"I will write a function `dfs(i, xor)`. `i` is the number I am looking at now. `xor` is the XOR of the numbers I took so far."

"When `i` reaches the end, one subset is done. I return its `xor`."

"Otherwise, I try both roads: take `nums[i]`, and skip it. I add the two results."

**Flowchart:**

```mermaid
flowchart TD
    A["dfs(i, xor)"] --> B{i == nums.length?}
    B -->|Yes| C["return xor (one subset is done)"]
    B -->|No| D["take = dfs(i + 1, xor ^ nums[i])"]
    D --> E["skip = dfs(i + 1, xor)"]
    E --> F["return take + skip"]
```

**Pseudocode:**
```
// dfs(i, xor):
//   if i is at the end: return xor
//   take = dfs(i + 1, xor ^ nums[i])   // use nums[i]
//   skip = dfs(i + 1, xor)             // do not use nums[i]
//   return take + skip
// answer = dfs(0, 0)
```

## I - Implement（実装）

```typescript
function subsetXORSum(nums: number[]): number {
  function dfs(i: number, xor: number): number {
    if (i === nums.length) return xor; // one subset is done

    const take = dfs(i + 1, xor ^ nums[i]); // use nums[i]
    const skip = dfs(i + 1, xor);           // do not use nums[i]
    return take + skip;
  }

  return dfs(0, 0);
}
```

We do not keep the subset as an array. We only keep its XOR. That is all we need.

### Alternative: Bitmask 💬 口で言えればいい

```typescript
function subsetXORSumMask(nums: number[]): number {
  const n = nums.length;
  let total = 0;
  for (let mask = 0; mask < (1 << n); mask++) {
    let xor = 0;
    for (let i = 0; i < n; i++) {
      if (mask & (1 << i)) xor ^= nums[i]; // bit i is 1 → take nums[i]
    }
    total += xor;
  }
  return total;
}
```

Each number from 0 to 2^n − 1 is one subset. Bit `i` is 1 → take `nums[i]`.

```
nums = [1, 3]
mask  binary  subset   XOR
 0     00     []       0
 1     01     [1]      1
 2     10     [3]      3
 3     11     [1,3]    2
```

## R - Review（振り返り）

"Let me walk through Test Case 1: `[1,3]`."

Calls happen in this order. Take first, then skip.

| Step | Call | Action | Returns |
|------|------|--------|---------|
| 1 | dfs(0, 0) | take 1 → dfs(1, 0^1) | |
| 2 | dfs(1, **1**) | take 3 → dfs(2, 1^3) | |
| 3 | dfs(2, **2**) | i = 2 = end | **2** |
| 4 | dfs(1, 1) | skip 3 → dfs(2, 1) | |
| 5 | dfs(2, **1**) | i = 2 = end | **1** |
| 6 | dfs(1, 1) | take + skip = 2 + 1 | **3** |
| 7 | dfs(0, 0) | skip 1 → dfs(1, 0) | |
| 8 | dfs(1, **0**) | take 3 → dfs(2, 0^3) | |
| 9 | dfs(2, **3**) | i = 2 = end | **3** |
| 10 | dfs(1, 0) | skip 3 → dfs(2, 0) | |
| 11 | dfs(2, **0**) | i = 2 = end | **0** |
| 12 | dfs(1, 0) | take + skip = 3 + 0 | **3** |
| 13 | dfs(0, 0) | take + skip = 3 + 3 | **6** |

**Answer: 6** ✓ The four "end" values (2, 1, 3, 0) are the four subsets.

"One number: `[7]`." → take: dfs(1, 7) returns 7. skip: dfs(1, 0) returns 0. 7 + 0 = 7. ✓

```typescript
console.log(subsetXORSum([1, 3]) === 6,                   "Test 1: happy path");
console.log(subsetXORSum([5, 1, 6]) === 28,               "Test 2: happy path (bigger)");
console.log(subsetXORSum([7]) === 7,                      "Test 3: one number");
console.log(subsetXORSum(Array(12).fill(20)) === 40960,   "Test 4: max size");
console.log(subsetXORSum([3, 4, 5, 6, 7, 8]) === 480,     "Example 3");
```

> 検証メモ: 上の5ケースと、ランダムな入力 2,000 個で、Backtracking 版・Bitmask 版・OR 版（VARIATIONS）の3つの答えが一致（`npx tsx` で実行）。

## E - Evaluate（評価）

**Time: O(2^n)** (n = length of nums)
- "Each number has two roads. So there are 2^n end points."
- "The whole tree has about 2 × 2^n calls. Each call does O(1) work."

**Space: O(n)**
- "The recursion goes n levels deep. I do not store the subsets."

**Why this approach?**
- "The problem asks about every subset. With n <= 12, 4096 subsets is small."
- "Take / skip is the same shape as Subsets (78). I can reuse it."

**Trade-off:**
| | Backtracking | Bitmask | OR × 2^(n−1) |
|---|---|---|---|
| Time | O(2^n) | O(n · 2^n) | O(n) |
| Space | O(n) (call stack) | O(1) | O(1) |
| Easy to explain | Yes | Yes | Needs a proof |

## VARIATIONS

### A. OR × 2^(n−1)（🔜 後で）

```typescript
function subsetXORSumOr(nums: number[]): number {
  let or = 0;
  for (const x of nums) or |= x;
  return or << (nums.length - 1); // or × 2^(n-1)
}
```

なぜ動くか、`[1,3]` で桁ごとに見る。

```
          1の桁  2の桁
  []   0    0      0
  [1]  1    1      0
  [3]  3    1      1
  [1,3]2    0      1
            ───    ───
  1 が立つ数  2      2      ← どちらも 4 個中ちょうど半分
```

- どこかの数字に立っている桁は、ちょうど **半分の部分集合**（2^(n−1) 個）で XOR に残る。
- どの数字にも立っていない桁は、XOR に一度も出ない。
- 「どこかの数字に立っている桁」を集めたもの = 全部の OR。
- だから答え = OR × 2^(n−1)。`[1,3]`: OR = 3、3 × 2 = 6 ✓

### B. 部分集合そのものを返す

78. Subsets は、XOR の代わりに今の部分集合（配列）を持って、end に着いたら結果に入れる。形は同じ take / skip。

## WHEN TO USE WHICH

**Q: When should I think "backtracking"?**
A: When the problem says "every subset", "every combination", or "every order", and n is small (about 20 or less).

**Q: Backtracking or bitmask?**
A: Both make 2^n subsets. Backtracking is easier to change later (for example, stop early). Bitmask has no recursion.

**Q: Why is n so small in this problem?**
A: 2^n grows very fast. 2^12 = 4096 is fine. 2^40 is too big. A small n is a hint: "you can try all of them."

## COMMON INTERVIEW QUESTIONS

**Q: Why don't you keep the subset in an array?**
A: "I only need its XOR. So I carry one number. It saves time and space."

**Q: Can you do better than O(2^n)?**
A: "Yes. Each bit that shows up in any number is in the XOR of exactly half the subsets. So the answer is the OR of all numbers times 2^(n−1). That is O(n)."

**Q: What is the XOR of the empty subset?**
A: "Zero. XOR with nothing is zero, like a sum of nothing is zero."

## RELATED PROBLEMS

- LeetCode 78: Subsets (Medium) — Same take / skip tree. Return the subsets
- LeetCode 90: Subsets II (Medium) — Take / skip, with duplicates
- LeetCode 39: Combination Sum (Medium) — Backtracking with a target
- LeetCode 136: Single Number (Easy) — XOR: same numbers cancel out

## HOW TO READ CODE ALOUD

**Code Symbols:**
- `xor ^ nums[i]` → "xor, XOR nums of i"
- `dfs(i + 1, xor)` → "call dfs with i plus one, and the same xor"
- `if (i === nums.length) return xor` → "if i is at the end, return xor"
- `1 << n` → "one shifted left by n" (= 2 to the n)
- `or |= x` → "or equals or, OR x"

**Complexity:**
- O(2^n) → "O of two to the n"
- O(n · 2^n) → "O of n times two to the n"

**Example Explanation Script:**
"Let me walk through nums 1 and 3.
For each number, I can take it or skip it.
Take 1, take 3: the XOR is 2.
Take 1, skip 3: the XOR is 1.
Skip 1, take 3: the XOR is 3.
Skip both: the XOR is 0.
2 plus 1 plus 3 plus 0 is 6."
