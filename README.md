# Rotate String (LeetCode 796)

## 📝 Problem Statement

You are given two strings `s` and `goal`.
Return `true` if and only if `s` can become `goal` after some number of **rotations**.

A rotation means moving the first character of `s` to the end of the string.
For example:

* `"abcde"` → `"bcdea"` → `"cdeab"` → `"deabc"` → `"eabcd"`

---

## 🔑 Key Idea

Instead of rotating step by step, use this trick:

1. Concatenate the string with itself:
   `s + s` contains **all possible rotations** of `s`.
   Example:

   ```
   s = "abcde"
   s+s = "abcdeabcde"
   ```

   Substrings inside `"abcdeabcde"` are: `"abcde"`, `"bcdea"`, `"cdeab"`, `"deabc"`, `"eabcd"` → all valid rotations.

2. If `goal` is one of those substrings, then it’s a valid rotation.

3. Also check length equality, because different-length strings can never match.

---

## ✅ Solution (C++23 using `.contains()`)

```cpp
#include <string>
using namespace std;

class Solution {
public:
    bool rotateString(string s, string goal) {
        return s.size() == goal.size() && (s + s).contains(goal);
    }
};
```

---

## ⚡ Explanation

* `s.size() == goal.size()` ensures they are comparable.
* `(s + s).contains(goal)` checks if `goal` is a substring of `s+s`.
* `.contains()` is a **C++23 feature**, a cleaner alternative to using `.find() != string::npos`.

---

## ⏱️ Complexity Analysis

* **Time:** `O(n)` where `n = s.size()` (substring search).
* **Space:** `O(n)` (for the concatenated string `s+s`).

---

## 📌 Example Walkthrough

Input:

```
s = "abcde"
goal = "cdeab"
```

Steps:

* `s + s = "abcdeabcde"`
* Check if `"cdeab"` is inside `"abcdeabcde"` → ✅ Yes.
  Output: `true`

---

## 🚀 Alternative Approaches

* Pre-C++23:

  ```cpp
  (s+s).find(goal) != string::npos
  ```
* Or check manually by simulating each rotation (`O(n^2)`), but inefficient.
