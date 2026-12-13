# LeetCode 2352. Equal Row and Column Pairs (Medium)

https://leetcode.com/problems/equal-row-and-column-pairs/

## 覚える範囲

| 解き方 | 区分 | 理由 |
|---|---|---|
| 行を文字列にして Map で数える → 列で引く（I - Implement） | ✅ 今覚える | 面接で書くのはこれ。O(n²) |
| 全部の行 × 全部の列を1つずつ比べる | 💬 口で言えればいい | 最初の案として話す。O(n³) |

覚えるのは2か所だけ。

```
rows.set(key, (rows.get(key) ?? 0) + 1)   ← 行を数える（SetAndMap.md の定番）
count += rows.get(key) ?? 0               ← 列と同じ行が何本あるか足す
```

## U - Understand（問題の理解）

- **What**: Count the pairs (row, column) that are the same list.
- **Input**: An n × n grid.
- **Output**: The number of pairs.

**Key insight**: Read a row left to right. Read a column top to bottom. If the two lists are the same, it is a pair.

```
grid = [[3, 2, 1],
        [1, 7, 6],
        [2, 7, 7]]

           col 1
             ↓
  row 0   3  2  1
  row 1   1  7  6
  row 2 → 2  7  7     row 2    = [2, 7, 7]
                      column 1 = [2, 7, 7]   ← same → 1 pair
```

**Clarifying Questions:**
- "Let me clarify — does the order matter?" → Yes. `[1,2]` and `[2,1]` are different.
- "If two rows are the same, and one column matches them, is that two pairs?" → Yes. (Example 2)
- "Is the grid always square?" → Yes. n × n.

**Constraints:**
- 1 <= n <= 200
- 1 <= grid[i][j] <= 10^5

**Test Cases:**

1. **Happy Path**: `[[3,2,1],[1,7,6],[2,7,7]]` → `1`
2. **Happy Path (same rows)**: `[[3,1,2,2],[1,4,4,5],[2,4,2,2],[2,4,2,2]]` → `3`
   ```
   row 2 = row 3 = [2,4,2,2]
   column 2      = [2,4,2,2]   → matches 2 rows → 2 pairs
   row 0 = column 0 = [3,1,2,2] → 1 pair
                                  total 3
   ```
3. **Edge Case (1 × 1)**: `[[1]]` → `1`
4. **Edge Case (no pairs)**: `[[1,2],[3,4]]` → `0`
5. **Constraint (numbers with many digits)**: `[[11,1],[1,11]]` → `2`
   ```
   Numbers go up to 10^5. So they can have many digits.
   This case breaks the key if you forget the comma. (See I - Implement.)
   ```

## M - Match（パターンマッチ）

**Pattern: Hash Map (count)**

"Comparing every row with every column is O of n cubed. I think we can use a hash map to make it faster."

Think of a name list. First, write down every row in the list. Then, for each column, look it up in the list.

```
Step 1: write every row in the Map (as a string)
   "3,2,1" → 1
   "1,7,6" → 1
   "2,7,7" → 1

Step 2: look up every column
   column 0 = "3,1,2" → not in Map → +0
   column 1 = "2,7,7" → 1 row     → +1
   column 2 = "1,6,7" → not in Map → +0
                                   total 1
```

**Why a Map, not a Set?** Two rows can be the same. We need **how many**.

| | Set | Map (count) |
|---|---|---|
| Example 2: rows 2 and 3 are both `[2,4,2,2]` | `{ "2,4,2,2" }` → says "yes" | `{ "2,4,2,2" → 2 }` → says "**2**" |
| Column 2 = `[2,4,2,2]` adds | 1 ✗ | 2 ✓ |

**Why a string?** A Map compares arrays by **where they live**, not by what is inside.

```typescript
const m = new Map();
m.set([2, 7, 7], 1);
m.get([2, 7, 7]);   // undefined ✗  ← a different array, even if it looks the same

m.set("2,7,7", 1);
m.get("2,7,7");     // 1 ✓          ← strings compare by what is inside
```

## P - Plan（プラン立て）

"First, I will turn each row into a string, like '2,7,7', and count them in a hash map.
Then, I will build each column as a string, the same way.
For each column, I look it up in the map and add its count.
That is O of n squared."

```mermaid
flowchart TD
    A[For each row: key = row joined by commas] --> B[rows map: key → count]
    B --> C[For each column j]
    C --> D[Build column j as a list, top to bottom]
    D --> E[key = column joined by commas]
    E --> F[count += rows.get key, or 0]
    F --> G{More columns?}
    G -->|Yes| C
    G -->|No| H[Return count]
```

**Pseudocode:**

```typescript
// 1. rows = new Map()
//    for each row: key = row.join(","); rows[key] += 1
// 2. count = 0
//    for j from 0 to n - 1:
//        col = [grid[0][j], grid[1][j], ..., grid[n-1][j]]
//        key = col.join(",")
//        count += rows[key] (or 0)
// 3. return count
```

## I - Implement（実装）

```typescript
function equalPairs(grid: number[][]): number {
    const n = grid.length;

    // ① count each row
    const rows = new Map<string, number>();
    for (const row of grid) {
        const key = row.join(",");
        rows.set(key, (rows.get(key) ?? 0) + 1);
    }

    // ② look up each column
    let count = 0;
    for (let j = 0; j < n; j++) {
        const col: number[] = [];
        for (let i = 0; i < n; i++) {
            col.push(grid[i][j]); // go down column j
        }
        count += rows.get(col.join(",")) ?? 0;
    }

    return count;
}
```

- `row.join(",")` — `[2, 7, 7]` → `"2,7,7"`.
- `grid[i][j]` with `i` going down — this reads column `j` top to bottom.

### ⚠️ Do not forget the comma

`join("")` (no comma) can make two different lists look the same.

```
[11, 1]  → join("")  → "111"
[1, 11]  → join("")  → "111"    ← same key ✗

[11, 1]  → join(",") → "11,1"
[1, 11]  → join(",") → "1,11"   ← different ✓
```

`[[11,1],[1,11]]` → with `""` you get **4**. With `","` you get **2** (correct).

### Alternative: compare everything 💬 口で言えればいい

"My first idea is to compare every row with every column. There are n rows and n columns. Each check is n numbers. So it is O of n cubed. With n = 200, that is 8 million steps. It works, but the hash map is faster."

## R - Review（振り返り）

**Test 2: `[[3,1,2,2],[1,4,4,5],[2,4,2,2],[2,4,2,2]]` → expected `3`**

```
         c0 c1 c2 c3
  row 0   3  1  2  2
  row 1   1  4  4  5
  row 2   2  4  2  2
  row 3   2  4  2  2
```

① Count rows:

| Step | row | key | rows |
|------|---|---|---|
| 1 | 0 | `"3,1,2,2"` | { 3,1,2,2→**1** } |
| 2 | 1 | `"1,4,4,5"` | { 3,1,2,2→1, 1,4,4,5→**1** } |
| 3 | 2 | `"2,4,2,2"` | { ..., 2,4,2,2→**1** } |
| 4 | 3 | `"2,4,2,2"` | { ..., 2,4,2,2→**2** } |

② Look up columns:

| Step | j | column (top → down) | rows.get | count |
|------|---|---|---|---|
| 1 | 0 | `"3,1,2,2"` | 1 | **1** |
| 2 | 1 | `"1,4,4,4"` | undefined → 0 | 1 |
| 3 | 2 | `"2,4,2,2"` | 2 | **3** |
| 4 | 3 | `"2,5,2,2"` | undefined → 0 | 3 |

Return **3** ✓

**Test 5: `[[11,1],[1,11]]` → expected `2`**

| Step | What | key | Result |
|------|---|---|---|
| 1 | row 0 | `"11,1"` | rows { 11,1→**1** } |
| 2 | row 1 | `"1,11"` | rows { 11,1→1, 1,11→**1** } |
| 3 | column 0 | `"11,1"` | count = **1** |
| 4 | column 1 | `"1,11"` | count = **2** |

Return **2** ✓

## E - Evaluate（評価）

- **Time: O(n²)**
  - Rows: n rows × join n numbers → O(n²)
  - Columns: n columns × build n numbers + join → O(n²)
- **Space: O(n²)**
  - The Map holds up to n keys. Each key is about n numbers long.

"The time is O of n squared. We look at each cell a fixed number of times. The space is also O of n squared, for the keys in the map."

| | Compare everything | Hash Map |
|---|---|---|
| Time | O(n³) | **O(n²)** |
| Space | O(1) | O(n²) |
| n = 200 | 8,000,000 steps | 80,000 steps |

Why the Map: we must read every cell at least once, which is already O(n²). So O(n²) is the best we can do.

## WHEN TO USE WHICH

**Q: When do I turn an array into a string key?**
A: When I need to use a whole list as a Map key. The Map cannot see inside arrays. A string can be compared by what is inside.

**Q: Set or Map here?**
A: Map. The same row can show up more than once. We need the count.

## COMMON INTERVIEW QUESTIONS

**Q: "Why do you use a comma in join?"**
A: "Without it, [11, 1] and [1, 11] both become '111'. The comma keeps them different."

**Q: "Can you do it without strings?"**
A: "Yes. I can compare row i and column j number by number. But that is O of n cubed. Or I could use a trie of rows. But the string key is simple and fast enough."

**Q: "Is O of n squared the best?"**
A: "Yes. We must read all n squared cells at least once."

## RELATED PROBLEMS

- 49. Group Anagrams (Medium) — turn each word into a key, count in a Map
- 867. Transpose Matrix (Easy) — rows become columns (`grid[i][j]` → `grid[j][i]`)
- 1. Two Sum (Easy) — Map to look up something you saw before

## HOW TO READ CODE ALOUD

| Code | How to say it |
|---|---|
| `row.join(",")` | "row, join with a comma" |
| `rows.set(key, (rows.get(key) ?? 0) + 1)` | "add one to the count of key" |
| `grid[i][j]` | "grid i j" / "row i, column j" |
| `count += rows.get(key) ?? 0` | "add the count of key, or zero" |
| O(n²) | "O of n squared" |
| O(n³) | "O of n cubed" |

**Example script:**

"Let me walk through this with an example. The grid is 3 by 3.
First, I turn each row into a string. 3,2,1 and 1,7,6 and 2,7,7. I count them in a map.
Then I read each column from top to bottom.
Column 0 is 3,1,2. It is not in the map. Add zero.
Column 1 is 2,7,7. It is in the map once. Add one.
Column 2 is 1,6,7. Not in the map. Add zero.
The answer is one."
