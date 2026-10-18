# LeetCode 1608. Special Array With X Elements Greater Than or Equal X (Easy)
https://leetcode.com/problems/special-array-with-x-elements-greater-than-or-equal-x/

## U - Understand（問題の理解）

- **What**: Find a number x. Exactly x numbers in nums must be >= x.
- **Input**: nums (array of numbers, 0 or more)
- **Output**: x, or -1 if no x works

**Clarifying Questions:**
- "Does x have to be in the array?" → No.
- "Can there be two answers?" → No. The answer is unique.
- "Is the array sorted?" → No.

**Constraints:**
- 1 <= nums.length <= 100
- 0 <= nums[i] <= 1000

**Key idea:** x can only be from 0 to n (n = length of nums).
If x is bigger than n, we need more than n numbers. We don't have that many.

```
nums = [0, 4, 3, 0, 4]   (n = 5)

x      :  0  1  2  3  4  5
count  :  5  3  3  3  2  0    ← how many numbers are >= x
match? :  ✗  ✗  ✗  ✓  ✗  ✗
```

**Test Cases:**

1. **Happy Path**: `nums = [0, 4, 3, 0, 4]` → `3`
2. **Happy Path**: `nums = [3, 5]` → `2`
3. **Edge Case**: `nums = [0, 0]` → `-1` (no x works)
4. **Edge Case**: `nums = [0]` → `-1` (one number, and it is 0)
5. **Constraint**: `nums = [1000]` → `1` (one big number. x can't be bigger than n = 1)

## M - Match（パターンマッチ）

**Pattern: Binary Search on Answer**

"I think we can use binary search on the answer here. Same idea as Koko Eating Bananas."

Why this pattern?
- We search for one number x in a range (0 to n).
- When x goes up, count goes down. When x goes up, x itself goes up.
- So they cross at most once. That's why the answer is unique.

```
x goes up   →  0  1  2  3  4  5
count goes down → 5  3  3  3  2  0

count > x   count > x   count > x   count == x   count < x   count < x
  (x is too small)                   (answer)      (x is too big)
```

- `count > x` → x is too small → go right
- `count < x` → x is too big → go left

## P - Plan（プラン立て）

"x can be 0 to n. So I search in that range."

"For each x, I count how many numbers are >= x. If count equals x, that's the answer."

"If count is bigger than x, I need a bigger x. If count is smaller, I need a smaller x."

**Flowchart:**

```mermaid
flowchart TD
    A[Start: left = 0, right = n] --> B{left <= right?}
    B -->|No| F[Return -1]
    B -->|Yes| C[mid = middle of left and right]
    C --> D[count = numbers >= mid]
    D --> E{count == mid?}
    E -->|Yes| G[Return mid]
    E -->|No| H{count > mid?}
    H -->|Yes| I[x is too small\nleft = mid + 1] --> B
    H -->|No| J[x is too big\nright = mid - 1] --> B
```

**Pseudocode:**
```
// set left = 0, right = n
// while left <= right:
//   mid = middle of left and right
//   count = how many numbers are >= mid
//   if count == mid: return mid
//   if count > mid: x is too small → left = mid + 1
//   else: x is too big → right = mid - 1
// return -1
```

## I - Implement（実装）

```typescript
function specialArray(nums: number[]): number {
    let left = 0;               // smallest x
    let right = nums.length;    // biggest x

    while (left <= right) {
        const mid = left + Math.floor((right - left) / 2);
        const count = countAtLeast(nums, mid);

        if (count === mid) {
            return mid;           // found x
        } else if (count > mid) {
            left = mid + 1;       // x is too small
        } else {
            right = mid - 1;      // x is too big
        }
    }

    return -1;
}

// How many numbers are >= x?
function countAtLeast(nums: number[], x: number): number {
    let count = 0;
    for (const num of nums) {
        if (num >= x) {
            count++;
        }
    }
    return count;
}
```

## R - Review（振り返り）

"Let me walk through Test Case 1: `nums = [0, 4, 3, 0, 4]`."

| Step | left | right | mid | count (>= mid) | Action | Result |
|------|------|-------|-----|----------------|--------|--------|
| 1 | 0 | 5 | 2 | 3 (4, 3, 4) | 3 > 2 → too small | left = **3** |
| 2 | 3 | 5 | 4 | 2 (4, 4) | 2 < 4 → too big | right = **3** |
| 3 | 3 | 3 | 3 | 3 (4, 3, 4) | 3 == 3 ✓ | return **3** |

"Now the case with no answer: `nums = [0, 0]`."

| Step | left | right | mid | count (>= mid) | Action | Result |
|------|------|-------|-----|----------------|--------|--------|
| 1 | 0 | 2 | 1 | 0 | 0 < 1 → too big | right = **0** |
| 2 | 0 | 0 | 0 | 2 (0, 0) | 2 > 0 → too small | left = **1** |
| - | 1 | 0 | - | - | left > right → done | return **-1** |

"Let me also check the other cases."

- **`[3, 5]`**: mid=1 → count=2 > 1 → left=2. mid=2 → count=2 ✓ → return 2. Correct.
- **`[0]`**: mid=0 → count=1 > 0 → left=1. mid=1 → count=0 < 1 → right=0. Return -1. Correct.
- **`[1000]`**: mid=0 → count=1 > 0 → left=1. mid=1 → count=1 ✓ → return 1. Correct.

```typescript
console.log(specialArray([0, 4, 3, 0, 4])); // Expected: 3
console.log(specialArray([3, 5]));          // Expected: 2
console.log(specialArray([0, 0]));          // Expected: -1
console.log(specialArray([0]));             // Expected: -1
console.log(specialArray([1000]));          // Expected: 1
```

## E - Evaluate（評価）

**Time: O(n log n)**
- "Binary search runs log n times. Each time, I count all n numbers. So it is O(n log n)."

**Space: O(1)**
- "Space is O(1). Just a few variables."

**Why this approach?**
- x is in a small range (0 to n), and count only goes down.
- So binary search can cut the range in half each time.
- No need to sort or change the input.

**Trade-off:**
| | Brute Force | Binary Search on Answer | Counting Array |
|---|---|---|---|
| Idea | Try every x from 0 to n | Cut the range in half | Count each value, then add from the top |
| Time | O(n²) | O(n log n) | O(n) |
| Space | O(1) | O(1) | O(n) |

→ "Counting is fastest, but it needs extra space. Binary search uses no extra space. For n <= 100, both are fine."

## VARIATIONS

### Sort + Binary Search

先にソートすると、「x 以上の数」は右端にまとまる。

```
sorted = [0, 0, 3, 4, 4]
                ↑
          index 2 から右が 3 以上 → count = 5 - 2 = 3
```

```typescript
function specialArraySorted(nums: number[]): number {
    nums.sort((a, b) => a - b);
    const n = nums.length;

    for (let x = 0; x <= n; x++) {
        // first index where nums[i] >= x
        let left = 0;
        let right = n;
        while (left < right) {
            const mid = left + Math.floor((right - left) / 2);
            if (nums[mid] < x) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        if (n - left === x) {
            return x;
        }
    }
    return -1;
}
```

- Time: O(n log n)（ソート）
- `while (left < right)` + `right = mid` は Lower Bound の形

## WHEN TO USE WHICH

Q: "Normal binary search or binary search on answer?"
A: "Normal: I look for a value inside the array.
    On answer: I look for a number in a range. x does not have to be in the array.
    Here, x does not have to be in nums. So it is binary search on answer."

Q: "Why `left <= right` here, but `left < right` in Koko?"
A: "Here, I return as soon as count equals mid. It is an exact match, like normal binary search.
    In Koko, I look for the smallest speed that works. That is a boundary, so I use left < right."

## COMMON INTERVIEW QUESTIONS

Q: "Why is right = n, not max(nums)?"
A: "We only have n numbers. So count can't be bigger than n.
    If x is bigger than n, count < x always. So x is never bigger than n."

Q: "Why is the answer unique?"
A: "When x goes up, count goes down or stays the same.
    So count and x cross at most once."

Q: "Can x be 0?"
A: "Only if no number is >= 0. But all numbers are >= 0, and n >= 1.
    So x = 0 never works. Starting from 0 is still fine. It just checks one extra value."

## RELATED PROBLEMS
- LeetCode 704: Binary Search (basic)
- LeetCode 875: Koko Eating Bananas (binary search on answer)
- LeetCode 274: H-Index (very similar idea: h papers with h or more citations)
- LeetCode 35: Search Insert Position (lower bound)

## HOW TO READ CODE ALOUD

### コードの読み方
| Code | Say This |
|------|----------|
| `num >= x` | "num is greater than or equal to x" |
| `count === mid` | "count equals mid" |
| `count > mid` | "count is greater than mid" |
| `right = nums.length` | "right is the length of nums" |

### 計算量の読み方
| Symbol | Say This |
|--------|----------|
| O(n log n) | "O of n log n" |
| O(n²) | "O of n squared" |

### 例を説明するスクリプト
"Let me walk through an example.
 nums is zero, four, three, zero, four. n is five.

 x can be zero to five.
 I try the middle, two.
 Three numbers are two or more. Three is bigger than two.
 So x is too small. I go right.

 I try four. Only two numbers are four or more. Two is smaller than four.
 So x is too big. I go left.

 I try three. Three numbers are three or more. Three equals three.
 The answer is three."
