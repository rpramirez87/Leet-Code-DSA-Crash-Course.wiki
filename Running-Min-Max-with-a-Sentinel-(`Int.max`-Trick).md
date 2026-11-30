# Running Min / Max with a Sentinel (`Int.max` Trick)

> **Remember:** If you only need the *smallest* (or *largest*) value, don't store every value and sort.
> Keep **one variable**, start it at a **sentinel**, and update it with `min` / `max` as you go.

| | |
|---|---|
| **Pattern** | Running minimum / maximum |
| **Replaces** | `results.append(x)` … `results.sorted().first` |
| **Time** | O(n) instead of O(n log n) |
| **Space** | O(1) instead of O(n) |
| **Seen in** | `minimumCardPickup` (2260), `largestUniqueNumber` (1133), sliding-window "shortest/longest" problems |

---

## 1. The anti-pattern

Collect every candidate, sort, take the first.

```swift
/// ❌ Stores every candidate just to throw all but one away.
///
/// - Complexity: O(n log n) time (the sort), O(n) extra space (the array).
var candidates = [Int]()
for ... {
    candidates.append(windowLength)
}
return candidates.sorted().first ?? -1
```

**Why it's wasteful**

- The array grows to as many entries as there are candidates → **O(n) space**.
- `sorted()` orders *all* of them → **O(n log n) time**, even though you need only one.
- Sorting can't stop early: it has to compare everything to know what's smallest.

---

## 2. The pattern

```swift
/// ✅ Keeps only the best value seen so far.
///
/// - Complexity: O(1) per update, O(n) overall, O(1) extra space.
var best = Int.max                 // sentinel: "nothing found yet"
for ... {
    best = min(best, candidate)    // the first real candidate always replaces the sentinel
}
return best == Int.max ? -1 : best // translate "still the sentinel" into the problem's "not found"
```

**Three parts, every time:**

| Step | Code | Purpose |
|---|---|---|
| 1. Initialize | `var best = Int.max` | Larger than any real answer, so it loses to the first candidate. |
| 2. Update | `best = min(best, candidate)` | One comparison per candidate, no storage. |
| 3. Translate | `best == Int.max ? -1 : best` | If nothing replaced the sentinel, nothing was found. |

---

## 3. Choosing the sentinel

| Looking for | Start at | Update with | "Not found" check |
|---|---|---|---|
| **Minimum** | `Int.max` | `min(best, x)` | `best == Int.max` |
| **Maximum** | `Int.min` | `max(best, x)` | `best == Int.min` |
| **Maximum of non-negative values** where "not found" = `-1` | `-1` | `max(best, x)` | none needed: `-1` *is* the answer |

> **Tip:** When the problem's "not found" value is *already* smaller than every valid answer
> (e.g. `-1` when values are `≥ 0`), start there and skip step 3 entirely.
> `largestUniqueNumber` does exactly this.

---

## 4. Worked example: minimumCardPickup

**Problem (2260):** Return the length of the shortest subarray containing a duplicate, or `-1`.

```swift
/// Returns the length of the shortest subarray that contains at least one duplicate card.
///
/// Keeps a map of each card's **most recent** index. When a card repeats, the shortest
/// window ending here starts at that previous copy. A running minimum tracks the best
/// window, so no list of windows is stored or sorted.
///
/// - Parameter cards: The card values, in order.
/// - Returns: The shortest window length, or `-1` if no card repeats.
/// - Complexity: O(n) time, O(n) space for the map; the minimum itself is O(1) space.
///
/// ```
/// minimumCardPickup([1, 2, 6, 2, 1])      // 3  ([2, 6, 2])
/// minimumCardPickup([7, 1, 2, 3, 7, 7])   // 2  ([7, 7])
/// minimumCardPickup([1, 0, 5, 3])         // -1
/// ```
func minimumCardPickup(_ cards: [Int]) -> Int {
    var lastSeen = [Int: Int]()   // card -> most recent index
    var answer = Int.max          // sentinel: no window found yet

    for (index, card) in cards.enumerated() {
        if let previous = lastSeen[card] {
            answer = min(answer, index - previous + 1)
        }
        lastSeen[card] = index    // always update, so the next match measures from the nearest copy
    }
    return answer == Int.max ? -1 : answer
}
```

**Trace:** `[1, 2, 6, 2, 1]`

| index | card | match? | window | `answer` |
|---|---|---|---|---|
| 0 | 1 | no | | `Int.max` |
| 1 | 2 | no | | `Int.max` |
| 2 | 6 | no | | `Int.max` |
| 3 | 2 | yes (index 1) | 3 − 1 + 1 = 3 | **3** |
| 4 | 1 | yes (index 0) | 4 − 0 + 1 = 5 | 3 (`min(3, 5)`) |

Result: `3`, never `Int.max`, so it's returned as is.

---

## 5. Variant: running maximum

**Problem (1133):** Return the largest number that appears exactly once, or `-1`.

```swift
/// Returns the largest value in `nums` that occurs exactly once.
///
/// Counts every value, then keeps a running maximum over values whose count is 1.
/// Because valid values are non-negative, `-1` doubles as both the sentinel and the
/// "not found" answer.
///
/// - Parameter nums: Values in `0...1000`.
/// - Returns: The largest unique value, or `-1` if none exists.
/// - Complexity: O(n) time, O(n) space.
func largestUniqueNumber(_ nums: [Int]) -> Int {
    var counts = [Int: Int]()
    for num in nums {
        counts[num, default: 0] += 1
    }

    var answer = -1                     // sentinel *and* "not found"
    for (num, count) in counts where count == 1 {
        answer = max(answer, num)
    }
    return answer                       // no translation step needed
}
```

> ❌ Don't: `counts.sorted(by: { $0.key > $1.key })` then return the first unique.
> The early return can't save you: the **sort already ran in full**. Measured: about 2.6× slower
> even in the early return's best case.

---

## 6. Alternative: Optional instead of a sentinel

Swift can express "nothing yet" with `nil` instead of a magic number:

```swift
/// Running minimum using `Optional`, with no sentinel value needed.
///
/// - Complexity: O(n) time, O(1) extra space.
var best: Int? = nil
for ... {
    best = min(best ?? candidate, candidate)
}
return best ?? -1
```

| | Sentinel (`Int.max`) | Optional (`Int?`) |
|---|---|---|
| Reads like the textbook | ✅ (C++ uses `INT_MAX`) | |
| No "magic number" | | ✅ |
| Safe if `Int.max` could be a real value | ❌ | ✅ |
| Interview default | ✅ | Mention as a Swift-idiomatic option |

---

## 7. Pitfalls

| ⚠️ Pitfall | Why it breaks | Fix |
|---|---|---|
| **Arithmetic on the sentinel** (`answer + 1`) | `Int.max + 1` **traps (crashes)** in Swift: integer overflow is checked. | Only *compare* against the sentinel; do math on real candidates. |
| **Forgetting step 3** | Returns `9223372036854775807` instead of `-1`. | Always end with `best == Int.max ? -1 : best`. |
| **Wrong sentinel direction** | `var best = 0` with `min` never changes when every candidate is > 0. | Min → `Int.max`; max → `Int.min` (or a known lower bound). |
| **Sentinel is a valid answer** | If `Int.max` can really occur, you can't tell "found" from "not found". | Use the Optional version. |
| **Using it when you need more than one value** | A single variable holds one best, not the top-k or all ties. | Top-k → heap; all ties → collect, but only the ties. |

---

## 8. Checklist

Before writing `results.append(...)` followed by `.sorted()` / `.min()` / `.max()`:

- [ ] Do I need **only one** value: the smallest or the largest?
- [ ] If yes → one variable, **not** an array.
- [ ] Minimum → start at `Int.max`; maximum → start at `Int.min` (or `-1` for non-negative data).
- [ ] Update with `min(best, x)` / `max(best, x)` inside the loop.
- [ ] Translate the untouched sentinel into the problem's "not found" value.
- [ ] Never add or subtract on the sentinel.

**One-liner to remember:**

> *Sorting finds **every** position. Min / max only needs **one**. Keep one variable.*