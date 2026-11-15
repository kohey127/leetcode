# LeetCode 746. Min Cost Climbing Stairs (Easy)

https://leetcode.com/problems/min-cost-climbing-stairs/

## 覚える範囲

| 解き方 | 区分 | 理由 |
|---|---|---|
| DP 配列（I - Implement） | ✅ 今覚える | 面接で書くのはこれ。「i 段目に来る一番安い方法 = 1つ下か2つ下の安い方」 |
| 変数2つだけ（Space O(1)） | 💬 口で言えればいい | "Can you use less memory?" と聞かれたら答える。コードは下にある |
| 再帰 + メモ（Top-down） | 🔜 後で | 同じ考え方を上から書いたもの。DP に慣れてから |

DP で覚えるのは1行だけ。

```
dp[i] = min(dp[i - 1] + cost[i - 1], dp[i - 2] + cost[i - 2])
        「1段下から来る」          「2段下から来る」
```

## U - Understand（問題の理解）

- **What**: Climb the stairs. Pay a cost to leave each step. Find the cheapest way to the top.
- **Input**: An array `cost`. `cost[i]` is what you pay when you leave step `i`.
- **Output**: The smallest total cost to reach the top.

**Key insight**: The top is **not** the last step. The top is one step **after** the last step.

```
cost = [10, 15, 20]

                       ┌─────┐
                       │ TOP │  index 3 (= cost.length)
                 ┌─────┤     │
                 │ 20  │     │  index 2
           ┌─────┤     │     │
           │ 15  │     │     │  index 1  ← start here (free)
     ┌─────┤     │     │     │
     │ 10  │     │     │     │  index 0  ← or start here (free)
─────┴─────┴─────┴─────┴─────┘
```

- You can start at step 0 or step 1. Starting is free.
- On a step, you pay its cost. Then you go up 1 or 2 steps.
- Best for this example: start at 1, pay 15, go up 2 → TOP. Total **15**.

**Clarifying Questions:**
- "Let me clarify — is the top at index `cost.length`, one after the last step?" → Yes.
- "Do I pay when I stand on a step, or when I leave it?" → When you leave it. Standing on the start step is free.
- "Can a cost be 0?" → Yes. `0 <= cost[i]`.

**Constraints:**
- 2 <= cost.length <= 1000
- 0 <= cost[i] <= 999

**Test Cases:**

1. **Happy Path**: `[10,15,20]` → `15`
2. **Happy Path (longer)**: `[1,100,1,1,1,100,1,1,100,1]` → `6`
3. **Edge Case (smallest input)**: `[5,3]` → `3`
   ```
   Start at 1, pay 3, go up 1 → TOP.   (Start at 0 costs 5.)
   ```
4. **Edge Case (all free)**: `[0,0]` → `0`
5. **Constraint (max size, all 999)**: one thousand `999`s → `499500`
   ```
   Jump 2 every time → stand on 500 steps → 500 × 999 = 499500
   ```

## M - Match（パターンマッチ）

**Pattern: Dynamic Programming (1D)**

"To reach step i, I must come from step i - 1 or step i - 2. I think we can use dynamic programming."

Think of a price list for each step. You fill it from the bottom. Each step looks only at the two steps below it.

```
To reach step 3, where did I come from?

   step 1 ──(pay 15, go up 2)──┐
                               ▼
                             step 3
                               ▲
   step 2 ──(pay 20, go up 1)──┘

   cheaper one wins
```

Why this pattern?
- The answer for step i uses the answers for i - 1 and i - 2.
- The same small question comes up again and again.
- So we save each answer once and use it again.

Show the difference side by side:

| | Try every path (recursion) | DP |
|---|---|---|
| How it works | Try 1 step and 2 steps, every time | Fill the list once, bottom to top |
| Same step computed | Many, many times | Once |
| Time | O(2ⁿ) | O(n) |

## P - Plan（プラン立て）

"First, the simple way. From each step, I try going up 1 and going up 2. But the paths split in two every time. That is O(2 to the n)."

"Better: let dp[i] be the cheapest cost to **stand on** step i. Steps 0 and 1 are free. Then each step is the cheaper of the two steps below it."

**Flowchart:**

```mermaid
flowchart TD
    A["n = cost.length"] --> B["dp[0] = 0, dp[1] = 0 (start is free)"]
    B --> C["i = 2"]
    C --> D{"i <= n?"}
    D -->|Yes| E["fromOne = dp[i-1] + cost[i-1]"]
    E --> F["fromTwo = dp[i-2] + cost[i-2]"]
    F --> G["dp[i] = min(fromOne, fromTwo)"]
    G --> H["i = i + 1"]
    H --> D
    D -->|No| I["return dp[n] (the top)"]
```

**Pseudocode:**
```
// n = number of steps
// dp has n + 1 slots (the last one is the top)
// dp[0] = 0, dp[1] = 0   (starting is free)
// for i from 2 to n:
//   from one step below  = dp[i - 1] + cost[i - 1]
//   from two steps below = dp[i - 2] + cost[i - 2]
//   dp[i] = the smaller one
// return dp[n]
```

## I - Implement（実装）

```typescript
function minCostClimbingStairs(cost: number[]): number {
  const n = cost.length;
  const dp = new Array(n + 1).fill(0); // dp[0] = dp[1] = 0

  for (let i = 2; i <= n; i++) {
    const fromOne = dp[i - 1] + cost[i - 1]; // came up 1 step
    const fromTwo = dp[i - 2] + cost[i - 2]; // came up 2 steps
    dp[i] = Math.min(fromOne, fromTwo);
  }

  return dp[n]; // the top
}
```

`n + 1` slots: index `n` is the top. The loop goes up to `i <= n`, not `i < n`.

### Alternative: Two variables only 💬 口で言えればいい

dp[i] only needs dp[i - 1] and dp[i - 2]. So we keep just two numbers.

```typescript
function minCostClimbingStairsO1(cost: number[]): number {
  let twoBelow = 0; // dp[i - 2]
  let oneBelow = 0; // dp[i - 1]

  for (let i = 2; i <= cost.length; i++) {
    const now = Math.min(oneBelow + cost[i - 1], twoBelow + cost[i - 2]);
    twoBelow = oneBelow;
    oneBelow = now;
  }

  return oneBelow;
}
```

"I only need the last two values. So I can drop the array. Space goes from O(n) to O(1)."

## R - Review（振り返り）

"Let me walk through Test Case 1: `[10,15,20]`. n = 3."

| Step | i | fromOne (dp[i-1] + cost[i-1]) | fromTwo (dp[i-2] + cost[i-2]) | dp |
|------|---|---|---|----|
| 0 | - | - | - | [0, 0, 0, 0] |
| 1 | 2 | 0 + 15 = 15 | 0 + 10 = 10 | [0, 0, **10**, 0] |
| 2 | 3 | 10 + 20 = 30 | 0 + 15 = 15 | [0, 0, 10, **15**] |
| 3 | 4 | stop (4 > 3) | | return dp[3] = **15** |

**Answer: 15** ✓

"Test Case 2: `[1,100,1,1,1,100,1,1,100,1]`. n = 10."

| Step | i | fromOne | fromTwo | dp[i] |
|------|---|---|---|----|
| 0 | - | - | - | dp[0] = 0, dp[1] = 0 |
| 1 | 2 | 0 + 100 = 100 | 0 + 1 = 1 | **1** |
| 2 | 3 | 1 + 1 = 2 | 0 + 100 = 100 | **2** |
| 3 | 4 | 2 + 1 = 3 | 1 + 1 = 2 | **2** |
| 4 | 5 | 2 + 1 = 3 | 2 + 1 = 3 | **3** |
| 5 | 6 | 3 + 100 = 103 | 2 + 1 = 3 | **3** |
| 6 | 7 | 3 + 1 = 4 | 3 + 100 = 103 | **4** |
| 7 | 8 | 4 + 1 = 5 | 3 + 1 = 4 | **4** |
| 8 | 9 | 4 + 100 = 104 | 4 + 1 = 5 | **5** |
| 9 | 10 | 5 + 1 = 6 | 4 + 100 = 104 | **6** |

**Answer: dp[10] = 6** ✓ Every step with 100 is skipped by "fromTwo".

"Smallest input: `[5,3]`." → i = 2: fromOne = 0 + 3 = 3, fromTwo = 0 + 5 = 5. dp[2] = 3. ✓

"All free: `[0,0]`." → i = 2: min(0, 0) = 0. ✓

```typescript
console.log(minCostClimbingStairs([10, 15, 20]) === 15,                         "Test 1: happy path");
console.log(minCostClimbingStairs([1, 100, 1, 1, 1, 100, 1, 1, 100, 1]) === 6,  "Test 2: longer");
console.log(minCostClimbingStairs([5, 3]) === 3,                                "Test 3: smallest input");
console.log(minCostClimbingStairs([0, 0]) === 0,                                "Test 4: all free");
console.log(minCostClimbingStairs(Array(1000).fill(999)) === 499500,            "Test 5: max size");
```

> 検証メモ: 上の5ケースと、ランダムな入力 2,000 個で、DP 配列版・変数2つ版・全探索（小さい入力のみ）の答えが一致。

## E - Evaluate（評価）

**Time: O(n)** (n = number of steps)
- "I go through the steps once. Each step does two additions and one min."

**Space: O(n)** (DP array) / **O(1)** (two variables)
- "The array has n + 1 slots. With two variables, I keep only two numbers."

**Why this approach?**
- Try every path: each step splits into two → O(2ⁿ).
- DP: each step is computed once → O(n).

**Trade-off:**
| | Try every path | DP array | Two variables |
|---|---|---|---|
| Time | O(2ⁿ) | O(n) | O(n) |
| Space | O(n) (call stack) | O(n) | O(1) |
| Easy to read | Yes | Yes | A little harder |

"I write the array first because it is easy to check. Then I say we can cut it to two variables."

## VARIATIONS

### A. Top-down: recursion + memo（🔜 後で）

Same idea, but start from the top and ask "how did I get here?".

```typescript
function minCostTopDown(cost: number[]): number {
  const memo = new Map<number, number>();
  const reach = (i: number): number => {
    if (i <= 1) return 0; // start is free
    if (memo.has(i)) return memo.get(i)!;
    const best = Math.min(reach(i - 1) + cost[i - 1], reach(i - 2) + cost[i - 2]);
    memo.set(i, best);
    return best;
  };
  return reach(cost.length);
}
```

### B. Another way to define dp

Some people use `dp[i]` = "cheapest cost to **leave** step i" (cost[i] is included).

```
dp[i] = cost[i] + min(dp[i - 1], dp[i - 2])
answer = min(dp[n - 1], dp[n - 2])
```

Same answer. Pick one and say clearly what dp[i] means.

## WHEN TO USE WHICH

**Q: When should I think "DP"?**
A: When the answer for i uses the answers for smaller i. And the same small question comes up many times.

**Q: Array or two variables?**
A: If dp[i] only looks at the last one or two values → two variables work. Write the array first. Then make it smaller.

**Q: Why is the top dp[n], not dp[n - 1]?**
A: Step n - 1 is the last step. You must still pay cost[n - 1] to leave it. The top is one more step.

## COMMON INTERVIEW QUESTIONS

**Q: What does dp[i] mean?**
A: "dp[i] is the cheapest cost to stand on step i. I have not paid cost[i] yet."

**Q: Why are dp[0] and dp[1] both 0?**
A: "I can start on step 0 or step 1 for free."

**Q: Can you use less memory?**
A: "Yes. dp[i] only needs the last two values. I keep two variables. Space becomes O(1)."

**Q: How is this different from Climbing Stairs (LeetCode 70)?**
A: "Problem 70 counts the ways, so it adds. This one finds the cheapest way, so it takes the min."

## RELATED PROBLEMS

- LeetCode 70: Climbing Stairs (Easy) — Same shape. Count ways with `+` instead of `min`
- LeetCode 509: Fibonacci Number (Easy) — The simplest "look at the last two" DP
- LeetCode 198: House Robber (Medium) — Take or skip. Look at the last two
- LeetCode 1137: N-th Tribonacci Number (Easy) — Look at the last three

## HOW TO READ CODE ALOUD

**Code Symbols:**
- `new Array(n + 1).fill(0)` → "make an array of n plus one zeros"
- `dp[i - 1] + cost[i - 1]` → "dp of i minus one, plus cost of i minus one"
- `Math.min(fromOne, fromTwo)` → "the smaller of from-one and from-two"
- `return dp[n]` → "return dp of n, the top"

**Complexity:**
- O(n) → "O of n"
- O(1) → "O of one" / "constant space"
- O(2ⁿ) → "O of two to the n"

**Example Explanation Script:**
"Let me walk through cost 10, 15, 20.
dp of i is the cheapest cost to stand on step i.
Step 0 and step 1 are free, so they are zero.
For step 2, from step 1 is 15, from step 0 is 10. I take 10.
For step 3, the top, from step 2 is 10 plus 20, which is 30. From step 1 is 0 plus 15, which is 15.
I take 15. So the answer is 15."
