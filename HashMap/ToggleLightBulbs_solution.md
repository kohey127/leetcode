# LeetCode 3842. Toggle Light Bulbs (Easy)

https://leetcode.com/problems/toggle-light-bulbs/

## 覚える範囲

| 解き方 | 区分 | 理由 |
|---|---|---|
| Set で on/off → 最後に sort（I - Implement） | ✅ 今覚える | 「あれば消す、なければ入れる」は Set の定番の動き |
| 長さ101の boolean 配列 | 💬 口で言えればいい | sort が要らない。"Can you avoid sorting?" と聞かれたら答える |

覚えるのは2か所だけ。

```
if (on.has(b)) on.delete(b); else on.add(b);   ← スイッチを押す
[...on].sort((a, b) => a - b)                  ← 小さい順に並べる
```

## U - Understand（問題の理解）

- **What**: Press the switch of each bulb in the list. Find which bulbs are on at the end.
- **Input**: An array `bulbs`. Each number is a bulb number (1 to 100).
- **Output**: The bulb numbers that are on, small to big.

**Key insight**: Press once → on. Press twice → off. A bulb is on if you press it an **odd** number of times.

```
bulbs = [10, 30, 20, 10]

press 10 → 10 ON
press 30 → 10 ON, 30 ON
press 20 → 10 ON, 30 ON, 20 ON
press 10 → 10 off, 30 ON, 20 ON
                       → [20, 30]
```

**Clarifying Questions:**
- "Let me clarify — are all bulbs off at the start?" → Yes.
- "Should the answer be sorted?" → Yes, small to big.
- "If no bulb is on, do I return an empty array?" → Yes.

**Constraints:**
- 1 <= bulbs.length <= 100
- 1 <= bulbs[i] <= 100

**Test Cases:**

1. **Happy Path**: `[10,30,20,10]` → `[20,30]`
2. **Edge Case (all off at the end)**: `[100,100]` → `[]`
3. **Edge Case (length 1)**: `[5]` → `[5]`
4. **Edge Case (3 presses)**: `[7,7,7]` → `[7]`
   ```
   on → off → on   (odd number of presses → on)
   ```
5. **Constraint (sort trap)**: `[10,9]` → `[9,10]`
   ```
   The Set keeps the order you put things in: {10, 9}
   So you must sort. And .sort() alone gives [10, 9]. (See E - Evaluate.)
   ```

## M - Match（パターンマッチ）

**Pattern: Hash Set (toggle)**

"I need to know if each bulb is on or off. I think we can use a Set. A bulb in the Set means it is on."

```
Set = the bulbs that are ON right now

press b:
   b in the Set?  → yes → take it out  (turn off)
                  → no  → put it in    (turn on)
```

This is the same Set as in [CountSpecialCharacters](CountSpecialCharacters_solution.md). Here we also **delete**.

## P - Plan（プラン立て）

"I will go through the array.
For each bulb, if it is in the Set, I delete it. If not, I add it.
At the end, the Set has only the bulbs that are on.
Then I turn the Set into an array and sort it."

```mermaid
flowchart TD
    A[Start: on = empty Set] --> B{More bulbs?}
    B -->|No| F[Return Set as array, sorted]
    B -->|Yes| C{on has b?}
    C -->|Yes| D[on.delete b]
    C -->|No| E[on.add b]
    D --> B
    E --> B
```

**Pseudocode:**

```typescript
// 1. on = new Set()
// 2. for each b in bulbs:
//      if on has b: delete b    (turn off)
//      else:        add b       (turn on)
// 3. return on as an array, sorted small to big
```

## I - Implement（実装）

```typescript
function toggleLightBulbs(bulbs: number[]): number[] {
    const on = new Set<number>();

    for (const b of bulbs) {
        if (on.has(b)) {
            on.delete(b); // turn off
        } else {
            on.add(b);    // turn on
        }
    }

    return [...on].sort((a, b) => a - b);
}
```

- `[...on]` — turn the Set into an array.
- `(a, b) => a - b` — sort numbers small to big. **Do not forget this.**

### Alternative: boolean array 💬 口で言えればいい

"Can you avoid sorting?" と聞かれたら:

"Yes. There are only 100 bulbs. I can use an array of size 101. Then I go from 1 to 100. The answer comes out sorted."

```typescript
function toggleLightBulbs(bulbs: number[]): number[] {
    const isOn = new Array(101).fill(false); // index 0 is not used

    for (const b of bulbs) {
        isOn[b] = !isOn[b]; // flip
    }

    const result: number[] = [];
    for (let i = 1; i <= 100; i++) {
        if (isOn[i]) result.push(i);
    }
    return result;
}
```

```
bulbs = [10, 30, 20, 10]

index  ... 10   ... 20   ... 30 ...
isOn   ... F→T→F    T        T
                                → go 1 to 100 → [20, 30]  (already sorted)
```

## R - Review（振り返り）

**Test 1: `[10,30,20,10]` → expected `[20,30]`**

| Step | b | on has b? | Action | on |
|------|---|---|---|---|
| 0 | - | - | - | `{}` |
| 1 | 10 | ✗ | add | `{**10**}` |
| 2 | 30 | ✗ | add | `{10, **30**}` |
| 3 | 20 | ✗ | add | `{10, 30, **20**}` |
| 4 | 10 | ✓ | delete | `{30, 20}` |
| end | | | `[...on]` | `[30, 20]` |
| end | | | sort | **`[20, 30]`** ✓ |

**Test 2: `[100,100]` → expected `[]`**

| Step | b | on has b? | Action | on |
|------|---|---|---|---|
| 1 | 100 | ✗ | add | `{**100**}` |
| 2 | 100 | ✓ | delete | `{}` |
| end | | | | **`[]`** ✓ |

**Test 4: `[7,7,7]` → expected `[7]`**

| Step | b | on has b? | Action | on |
|------|---|---|---|---|
| 1 | 7 | ✗ | add | `{**7**}` |
| 2 | 7 | ✓ | delete | `{}` |
| 3 | 7 | ✗ | add | `{**7**}` |
| end | | | | **`[7]`** ✓ |

## E - Evaluate（評価）

- **Time: O(n log n)**
  - Go through the array: O(n)
  - Sort: at most n bulbs → O(n log n)
  - (The Set can hold at most 100 bulbs. So you can also say O(n).)
- **Space: O(n)**
  - The Set holds at most n bulbs (and never more than 100).

"The time is O of n log n, because of the sort. The space is O of n for the Set."

### The sort trap

`.sort()` with nothing inside sorts numbers **as text**.

| | `.sort()` | `.sort((a, b) => a - b)` |
|---|---|---|
| `[10, 9]` | `[10, 9]` ✗ ("1" comes before "9") | `[9, 10]` ✓ |
| `[20, 3, 100]` | `[100, 20, 3]` ✗ | `[3, 20, 100]` ✓ |

For numbers, always write `(a, b) => a - b`.

### Set vs boolean array

| | Set + sort | boolean array (101) |
|---|---|---|
| Time | O(n log n) | O(n + 100) = O(n) |
| Space | O(n) | O(101) = O(1) |
| Sort needed | Yes | No |
| Works if bulb numbers are huge | Yes | No (array too big) |

Why the Set: it works for any bulb number. The array only works because the max is 100.

## WHEN TO USE WHICH

**Q: Set or array?**
A: If the numbers are small (like 1 to 100), an array is fine and skips the sort. If the numbers can be big (like 10⁹), use a Set.

**Q: Why not a Map of counts?**
A: You can count presses and keep the odd ones. But you only need on/off. A Set already says "on or off". A Map holds more than you need.

## COMMON INTERVIEW QUESTIONS

**Q: "What if the bulb numbers can be up to 10⁹?"**
A: "Then an array is too big. I will use the Set. The sort still works."

**Q: "Is there another way to think about it?"**
A: "Yes. A bulb is on if it shows up an odd number of times. So I could count each number and keep the odd ones."

## RELATED PROBLEMS

- 136. Single Number (Easy) — same "add, then remove" idea. XOR also works.
- 3120. Count the Number of Special Characters I (Easy) — Set for "is it there?"
- 319. Bulb Switcher (Medium) — bulbs again, but a math trick

## HOW TO READ CODE ALOUD

| Code | How to say it |
|---|---|
| `const on = new Set<number>();` | "on is a new Set of numbers" |
| `on.has(b)` | "on has b" |
| `on.delete(b)` | "on, delete b" |
| `[...on]` | "spread on into an array" |
| `.sort((a, b) => a - b)` | "sort, a minus b" / "sort small to big" |
| `isOn[b] = !isOn[b]` | "is-on of b equals not is-on of b" / "flip it" |
| O(n log n) | "O of n log n" |

**Example script:**

"Let me walk through this with an example. The bulbs are 10, 30, 20, 10.
I start with an empty Set. The Set holds the bulbs that are on.
10 is not in the Set, so I add it. Same for 30 and 20.
Then 10 again. It is in the Set, so I delete it.
Now the Set has 30 and 20. I sort them. The answer is 20, 30."
