# LeetCode 3120. Count the Number of Special Characters I (Easy)

https://leetcode.com/problems/count-the-number-of-special-characters-i/

## 覚える範囲

| 解き方 | 区分 | 理由 |
|---|---|---|
| Set に全部入れて、a〜z を見る（I - Implement） | ✅ 今覚える | 面接で書くのはこれ。「入れる → 聞く」の2ステップだけ |
| 長さ26の boolean 配列2本 | 💬 口で言えればいい | "Can you do it without a Set?" と聞かれたら答える |
| ビット演算（26ビットのマスク2つ） | 🔜 後で | 速いが読みにくい。Bit Manipulation を学んでから |

覚えるのは1行だけ。

```
if (seen.has(c) && seen.has(c.toUpperCase())) count++;
       「小文字がある」     「大文字もある」
```

## U - Understand（問題の理解）

- **What**: Count letters that show up as **both** small and big.
- **Input**: A string `word`. Only `a-z` and `A-Z`.
- **Output**: How many letters are "special".

**Key insight**: Order does not matter. Count does not matter. Only "is it there or not?"

```
word = "aaAbcBC"

         small   big
   a  →   ✓      ✓    → special
   b  →   ✓      ✓    → special
   c  →   ✓      ✓    → special
                         answer = 3
```

**Clarifying Questions:**
- "Let me clarify — does the order matter? Can the big letter come first?" → No, order does not matter. (Order matters in Part II.)
- "If 'a' shows up three times, do I count it three times?" → No. Each letter counts once.
- "Can the string have digits or spaces?" → No. Only English letters.

**Constraints:**
- 1 <= word.length <= 50
- Only lowercase and uppercase English letters

**Test Cases:**

1. **Happy Path**: `"aaAbcBC"` → `3`
2. **Happy Path (only one)**: `"abBCab"` → `1`
   ```
   a → small only   ✗
   b → small + big  ✓
   c → big only     ✗   ('C' is there, 'c' is not)
   ```
3. **Edge Case (no big letters)**: `"abc"` → `0`
4. **Edge Case (length 1)**: `"A"` → `0`
5. **Edge Case (big comes first)**: `"Aa"` → `1`  ← order does not matter
6. **Constraint (max length 50)**: 50 letters is tiny. Any O(n) or O(26 · n) way is fine.

## M - Match（パターンマッチ）

**Pattern: Hash Set (membership check)**

"I only need to know if a letter is there or not. I think we can use a Set."

Think of a check list on a wall. First, walk through the word and put a ✓ for every letter you see. Then look at the list for `a` to `z`.

```
Step 1: put every letter in the Set
  "abBCab" → Set { a, b, B, C }

Step 2: ask the Set, for a to z
  a? ✓  A? ✗   → no
  b? ✓  B? ✓   → yes  ← count = 1
  c? ✗          → no
  ...
```

Why not check while reading the word one time?

| | Check while reading (1 pass) | Put all in Set, then check (2 steps) |
|---|---|---|
| `"aA"` | see `a` → no `A` yet ✗ / see `A` → `a` there ✓ | Set {a, A} → a ✓ A ✓ |
| `"aAaA"` | ✓ at 2nd, ✓ at 4th → **counted twice** ✗ | Set {a, A} → counted once ✓ |

The 1-pass way can count the same letter twice. You need extra work to stop it. The 2-step way has no such problem.

## P - Plan（プラン立て）

"First, I will put every letter of the word into a Set.
Then, I will go through `a` to `z`.
For each letter, I check if the small one and the big one are both in the Set.
If yes, I add one to the count."

```mermaid
flowchart TD
    A[Put every letter into a Set] --> B[c = 'a']
    B --> C{c <= 'z'?}
    C -->|No| G[Return count]
    C -->|Yes| D{Set has c AND c.toUpperCase?}
    D -->|Yes| E[count++]
    D -->|No| F[c = next letter]
    E --> F
    F --> C
```

**Pseudocode:**

```typescript
// 1. seen = new Set(word)
// 2. count = 0
// 3. for each letter c from 'a' to 'z':
//      if seen has c and seen has C (big):
//          count++
// 4. return count
```

## I - Implement（実装）

```typescript
function numberOfSpecialChars(word: string): number {
    const seen = new Set(word);
    let count = 0;

    for (let i = 0; i < 26; i++) {
        const small = String.fromCharCode(97 + i); // 'a' is 97
        const big = small.toUpperCase();
        if (seen.has(small) && seen.has(big)) {
            count++;
        }
    }

    return count;
}
```

- `new Set(word)` — a string is iterable. So the Set gets each letter.
- `97 + i` — `'a'` is 97, `'b'` is 98, ... `'z'` is 122.

### Alternative: Two boolean arrays 💬 口で言えればいい

"Can you do it without a Set?" と聞かれたら:

"Yes. I can use two arrays of size 26. One for small letters, one for big letters."

```typescript
function numberOfSpecialChars(word: string): number {
    const small = new Array(26).fill(false);
    const big = new Array(26).fill(false);

    for (const ch of word) {
        if (ch >= 'a' && ch <= 'z') {
            small[ch.charCodeAt(0) - 97] = true; // 'a' is 97
        } else {
            big[ch.charCodeAt(0) - 65] = true;   // 'A' is 65
        }
    }

    let count = 0;
    for (let i = 0; i < 26; i++) {
        if (small[i] && big[i]) count++;
    }
    return count;
}
```

```
word = "abBCab"

index   0  1  2  3 ...
        a  b  c  d
small  [T, T, F, F, ...]
big    [F, T, T, F, ...]
both    ✗  ✓  ✗  ✗        → count = 1
```

## R - Review（振り返り）

**Test 1: `"abBCab"` → expected `1`**

First, build the Set: `"abBCab"` → `{ a, b, B, C }`

| Step | small | big | has small? | has big? | count |
|------|---|---|---|---|---|
| 1 | a | A | ✓ | ✗ | 0 |
| 2 | b | B | ✓ | ✓ | **1** |
| 3 | c | C | ✗ | ✓ | 1 |
| 4 | d | D | ✗ | ✗ | 1 |
| ... | ... | ... | ✗ | ✗ | 1 |
| 26 | z | Z | ✗ | ✗ | 1 |

Return **1** ✓

**Test 2: `"aaAbcBC"` → expected `3`**

Set: `{ a, A, b, c, B, C }`

| Step | small | big | has small? | has big? | count |
|------|---|---|---|---|---|
| 1 | a | A | ✓ | ✓ | **1** |
| 2 | b | B | ✓ | ✓ | **2** |
| 3 | c | C | ✓ | ✓ | **3** |
| 4〜26 | d〜z | D〜Z | ✗ | ✗ | 3 |

Return **3** ✓

**Test 3: `"Aa"` → expected `1`** (big comes first)

Set: `{ A, a }` — the Set does not keep order for our check. `a` ✓ `A` ✓ → **1** ✓

**Test 4: `"A"` → expected `0`**

Set: `{ A }` — `a` ✗ → nothing counted → **0** ✓

## E - Evaluate（評価）

- **Time: O(n)**
  - Build the Set: go through `n` letters → O(n)
  - Check `a` to `z`: always 26 times → O(26) = O(1)
  - Total: O(n + 26) = **O(n)**
- **Space: O(1)**
  - The Set holds at most 52 letters (26 small + 26 big). It does not grow with `n`.

"The time is O of n. The space is O of one, because the Set has at most 52 letters."

| | Set | Two boolean arrays | Check `word.includes` for each letter |
|---|---|---|---|
| Time | O(n) | O(n) | O(26 · n) = O(n) |
| Space | O(1) (≤ 52) | O(1) (52 booleans) | O(1) |
| Easy to read | Yes | A little longer | Yes, but slow if the alphabet is big |

Why the Set: shortest code, and it says the idea directly — "is it there?"

## VARIATIONS

### A. Part II（LeetCode 3121）🔜 後で

Part II adds a rule: **every** small `c` must come **before** the **first** big `C`.

```
"aaAbcBC"  →  Part I: 3   Part II: 3
"abBCab"   →  Part I: 1   Part II: 0   ← 'b' shows up after 'B'
```

Now order matters. So a Set is not enough. You save the **last** index of each small letter and the **first** index of each big letter. Then check `lastSmall[c] < firstBig[c]`.

## WHEN TO USE WHICH

**Q: Set or array of size 26?**
A: Both are fine. Use a Set when the letters can be anything. Use an array when you know it is only `a-z`. The array is a little faster, but the Set is easier to read.

**Q: When do I need a Map, not a Set?**
A: When you need **how many** or **where**. Here we only need "is it there?" → Set. In Part II we need "where?" → Map or array of indexes.

## COMMON INTERVIEW QUESTIONS

**Q: "What if the string has other characters, like digits?"**
A: "My code still works. I only ask about `a` to `z`. Other characters sit in the Set but I never ask about them."

**Q: "Can you do it in one pass?"**
A: "Yes. When I see a letter, I check if the other case is already in the Set. But I must not count the same letter twice. So I keep a second Set of letters already counted."

**Q: "What is the space if the alphabet is not limited?"**
A: "Then it is O(k), where k is the number of different characters."

## RELATED PROBLEMS

- 3121. Count the Number of Special Characters II (Medium) — order matters
- 2309. Greatest English Letter in Upper and Lower Case (Easy) — same check, return the biggest one
- 217. Contains Duplicate (Easy) — Set for "seen before?"
- 1832. Check if the Sentence Is Pangram (Easy) — Set of letters, check all 26

## HOW TO READ CODE ALOUD

| Code | How to say it |
|---|---|
| `const seen = new Set(word);` | "seen is a new Set of word" |
| `String.fromCharCode(97 + i)` | "string from char code, ninety-seven plus i" |
| `small.toUpperCase()` | "small, to upper case" |
| `seen.has(small) && seen.has(big)` | "seen has small, and seen has big" |
| `count++` | "count plus plus" / "add one to count" |
| O(n) | "O of n" |
| O(1) | "O of one" |

**Example script:**

"Let me walk through this with an example. The word is `abBCab`.
First, I put every letter into a Set. The Set is a, b, big B, big C.
Then I go from a to z.
For a, I have small a, but no big A. So no.
For b, I have small b and big B. So yes. Count is one.
For c, I have big C, but no small c. So no.
The rest are not in the Set. So the answer is one."
