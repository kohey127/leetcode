# Set と Map リファレンス（TypeScript）

Hash Set / Hash Map を TypeScript で使うときの早見表。

| 一般名 | TypeScript | 持つもの | 使う場面 |
|---|---|---|---|
| Hash Set | `Set` | key だけ | 「ある / ない」だけ知りたい |
| Hash Map | `Map` | key → value | 「何回？」「どこ？」も知りたい |

面接では `Set` を "hash set"、`Map` を "hash map" と呼ぶ。

---

## 1. Set: 「ある / ない」だけを持つ箱

```typescript
const s = new Set<string>();
s.add("a");       // { a }
s.add("a");       // { a }      ← 同じものは入らない（無視される）
s.add("A");       // { a, A }   ← 大文字と小文字は別もの
s.has("a");       // true
s.delete("a");    // { A }
s.size;           // 1          ← () は付けない
```

### 作り方

| 書き方 | 中身 |
|---|---|
| `new Set("aab")` | `{ a, b }`：文字列は1文字ずつに分かれる |
| `new Set([1, 1, 2])` | `{ 1, 2 }`：配列から作れる |
| `[...new Set([1, 1, 2])]` | `[1, 2]`：配列の重複を消す定番 |

### 重複が消える様子

```
new Set("aaAbcBC")

a → 入れる          { a }
a → もうある、無視   { a }
A → 入れる          { a, A }
b → 入れる          { a, A, b }
c → 入れる          { a, A, b, c }
B → 入れる          { a, A, b, c, B }
C → 入れる          { a, A, b, c, B, C }
```

---

## 2. Map: 「key → value」のペアを持つ箱

```typescript
const m = new Map<string, number>();
m.set("a", 1);           // { a → 1 }
m.set("a", 5);           // { a → 5 }   ← 同じ key は上書き
m.get("a");              // 5
m.get("z");              // undefined   ← ないときは undefined
m.has("a");              // true
m.delete("a");
m.size;                  // 0
```

### 数を数える定番

```typescript
const count = new Map<string, number>();
for (const c of "aab") {
    count.set(c, (count.get(c) ?? 0) + 1);
}
// { a → 2, b → 1 }
```

`?? 0` は「undefined なら 0 を使う」という意味。最初の1回目は `get` が undefined を返すので必要。

### 場所を覚える定番（Two Sum）

```typescript
const indexOf = new Map<number, number>();
indexOf.set(nums[i], i);   // 値 → index
```

---

## 3. 回し方

```typescript
for (const x of s) {}            // Set: 中身を1つずつ（重複なし）
for (const [k, v] of m) {}       // Map: key と value のペア
for (const k of m.keys()) {}     // Map: key だけ
for (const v of m.values()) {}   // Map: value だけ
```

---

## 4. Set と Map を並べると

| | Set | Map |
|---|---|---|
| 持つもの | key だけ | key → value |
| 入れる | `add(x)` | `set(k, v)` |
| 取り出す | なし（`has` で聞くだけ） | `get(k)` |
| 同じものを入れると | 無視される | 上書きされる |
| 数 | `size` | `size` |
| 速さ | `add` / `has` / `delete` は O(1) | `set` / `get` / `has` / `delete` は O(1) |

---

## 5. ハマりどころ

### 元の文字列を回すと重複する

```typescript
const seen = new Set(word);
for (const c of word) {}   // ✗ word には "a" が何回も出てくる
for (const c of seen) {}   // ✓ seen には "a" が1回だけ
```

```
word = "aaAbcBC"

for (const c of word) → a, a, A, b, c, B, C   ← a が2回
for (const c of seen) → a, A, b, c, B, C      ← a は1回
```

実例: `HashMap/CountSpecialCharacters_solution.md`

### `size` は () を付けない

```typescript
s.size     // ✓
s.size()   // ✗ エラー
arr.length // 配列は length
```

### Map の `get` は undefined を返すことがある

```typescript
m.get("z") + 1          // ✗ undefined + 1 = NaN
(m.get("z") ?? 0) + 1   // ✓ 1
```
