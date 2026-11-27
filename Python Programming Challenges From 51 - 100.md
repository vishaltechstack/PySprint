# 50 More Python Programming Challenges (51–100: Basic to Advanced)

A second curated collection of 50 unique Python programming challenges progressing from foundational syntax to advanced algorithms and data structures. Each challenge includes a clear problem statement, an easy-to-understand step-by-step prompt, and an example—without giving away the code solution.

---

## Part 1: Basic Challenges (51–67)

### 51. Leap Year Validator
**The Problem:**
Write a program that takes a year as an integer and determines whether it is a **leap year**. A year is a leap year if it is divisible by `4`, except for end-of-century years which must also be divisible by `400`.

**How to approach this (Prompt):**
*   **Step 1:** Read the integer `year` from the user.
*   **Step 2:** Check if `year % 400 == 0`—if true, it is a leap year (`True`).
*   **Step 3:** Otherwise, check if `year % 100 == 0`—if true, it is **not** a leap year (`False`).
*   **Step 4:** Finally, check if `year % 4 == 0` (`True`), else print `False`.

**Example:**
*   **Input:** `2000` -> **Output:** `True`
*   **Input:** `1900` -> **Output:** `False`

---

### 52. Digit Sum & Digital Root
**The Problem:**
Given a non-negative integer, repeatedly add all its digits until the result has only **one digit** (the digital root), and print that single digit.

**How to approach this (Prompt):**
*   **Step 1:** Start a `while num >= 10` loop so it keeps running as long as `num` has two or more digits.
*   **Step 2:** Inside the loop, convert `num` to a string, loop over its characters, convert each back to `int`, and sum them up.
*   **Step 3:** Assign that new sum back to `num`.
*   **Step 4:** Once the loop ends, print `num`.

**Example:**
*   **Input:** `9875`
*   **Output:** `2` *(Explanation: $9+8+7+5 = 29 \rightarrow 2+9 = 11 \rightarrow 1+1 = 2$)*

---

### 53. Pangram Sentence Checker
**The Problem:**
Determine whether a given sentence is a **pangram**—a sentence that contains every single letter of the English alphabet (`a` through `z`) at least once, ignoring case.

**How to approach this (Prompt):**
*   **Step 1:** Convert the input sentence to lowercase using `.lower()`.
*   **Step 2:** Create a `set` of all alphabetic characters found in the sentence using `{ch for ch in sentence if 'a' <= ch <= 'z'}`.
*   **Step 3:** Check if the length of that set equals `26`.
*   **Step 4:** Print `True` if the length is `26`, otherwise `False`.

**Example:**
*   **Input:** `"The quick brown fox jumps over the lazy dog"`
*   **Output:** `True`

---

### 54. List Rotation by K Steps
**The Problem:**
Given a list of elements and a positive integer `k`, rotate the list to the **right** by `k` steps (elements shifted off the end wrap around to the front).

**How to approach this (Prompt):**
*   **Step 1:** Handle cases where `k` is larger than the list length by setting `k = k % len(nums)` (if the list is non-empty).
*   **Step 2:** Slice the last `k` elements using `nums[-k:]`.
*   **Step 3:** Slice the remaining front elements using `nums[:-k]`.
*   **Step 4:** Concatenate the two slices (`nums[-k:] + nums[:-k]`) and print the result.

**Example:**
*   **Input:** `nums = [1, 2, 3, 4, 5]`, `k = 2`
*   **Output:** `[4, 5, 1, 2, 3]`

---

### 55. Strong Password Validator
**The Problem:**
Write a program that checks whether a password string is strong based on four rules: at least `8` characters long, contains at least one uppercase letter, at least one lowercase letter, and at least one digit.

**How to approach this (Prompt):**
*   **Step 1:** Check `len(password) >= 8` first; if false, print `False` immediately.
*   **Step 2:** Use Python's `any()` function with `.isupper()`, `.islower()`, and `.isdigit()` across the characters of `password`.
*   **Step 3:** Combine all four boolean checks using `and`.
*   **Step 4:** Print the final boolean result.

**Example:**
*   **Input:** `"Pyth0nRocks"`
*   **Output:** `True`

---

### 56. Reverse Words in a Sentence
**The Problem:**
Given a sentence string, reverse the **order of the words** without reversing the characters inside each word, and remove any extra leading, trailing, or multiple spaces between words.

**How to approach this (Prompt):**
*   **Step 1:** Call `.split()` with no arguments on the input string—this automatically strips extra spaces and splits into clean words.
*   **Step 2:** Reverse the list of words using `[::-1]` or `.reverse()`.
*   **Step 3:** Join the reversed list back together with a single space using `" ".join(...)`.
*   **Step 4:** Print the resulting string.

**Example:**
*   **Input:** `"  hello   world  python  "`
*   **Output:** `"python world hello"`

---

### 57. Greatest Common Divisor (Euclidean Algorithm)
**The Problem:**
Find the **Greatest Common Divisor (GCD)** of two positive integers without using `math.gcd()`.

**How to approach this (Prompt):**
*   **Step 1:** Read two positive integers `a` and `b`.
*   **Step 2:** Run a `while b != 0` loop.
*   **Step 3:** Inside the loop, update `a, b = b, a % b` using Python tuple unpacking.
*   **Step 4:** When `b` reaches `0`, print `a`.

**Example:**
*   **Input:** `a = 48`, `b = 18`
*   **Output:** `6`

---

### 58. Matrix Diagonal Sum
**The Problem:**
Given a square `N x N` 2D list of integers, compute the sum of both the primary diagonal (top-left to bottom-right) and secondary diagonal (top-right to bottom-left), without counting the center element twice if `N` is odd.

**How to approach this (Prompt):**
*   **Step 1:** Get `n = len(matrix)` and initialize `total = 0`.
*   **Step 2:** Loop `i` from `0` to `n - 1`.
*   **Step 3:** Add `matrix[i][i]` (primary) and `matrix[i][n - 1 - i]` (secondary) to `total`.
*   **Step 4:** If `n % 2 == 1`, subtract the overlapping center cell `matrix[n // 2][n // 2]` once, then print `total`.

**Example:**
*   **Input:** `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]`
*   **Output:** `25` *(Explanation: $1 + 5 + 9 + 3 + 7 = 25$)*

---

### 59. Find All Pairs With a Target Sum
**The Problem:**
Given a list of unique integers and a target integer, find all unique pairs of numbers that add up to the target.

**How to approach this (Prompt):**
*   **Step 1:** Create an empty `seen = set()` and an empty list `pairs = []`.
*   **Step 2:** Loop through each `num` in `nums`.
*   **Step 3:** Calculate `complement = target - num`. If `complement` is in `seen`, append `(complement, num)` to `pairs`.
*   **Step 4:** Add `num` to `seen` and print `pairs` after the loop ends.

**Example:**
*   **Input:** `nums = [2, 7, 11, 15, 3, 6]`, `target = 9`
*   **Output:** `[(2, 7), (3, 6)]`

---

### 60. Harshad (Niven) Number Checker
**The Problem:**
Determine if a positive integer is a **Harshad number**—a number that is evenly divisible by the sum of its own digits.

**How to approach this (Prompt):**
*   **Step 1:** Convert the integer to a string and compute the sum of its digits using `sum(int(d) for d in str(num))`.
*   **Step 2:** Check if `num % digit_sum == 0`.
*   **Step 3:** Print `True` if divisible, otherwise `False`.

**Example:**
*   **Input:** `18`
*   **Output:** `True` *(Explanation: $1 + 8 = 9$, and $18 \div 9 = 2$)*

---

### 61. Flatten a Nested List (One Level)
**The Problem:**
Given a list containing sublists (e.g., `[[1, 2], [3, 4], [5]]`), flatten it into a single 1D list.

**How to approach this (Prompt):**
*   **Step 1:** Initialize an empty list `flat = []`.
*   **Step 2:** Loop through each `sublist` in the outer list.
*   **Step 3:** Use `flat.extend(sublist)` (or an inner loop with `.append()`) to add all items into `flat`.
*   **Step 4:** Print `flat`.

**Example:**
*   **Input:** `[[1, 2], [3, 4, 5], [6]]`
*   **Output:** `[1, 2, 3, 4, 5, 6]`

---

### 62. CamelCase to snake_case Converter
**The Problem:**
Convert a string written in `camelCase` or `PascalCase` into `snake_case` (all lowercase with underscores before each capital letter).

**How to approach this (Prompt):**
*   **Step 1:** Create an empty list `chars = []`.
*   **Step 2:** Loop through `i, ch` using `enumerate(text)`.
*   **Step 3:** If `ch.isupper()` and `i > 0`, append `"_"` to `chars` first.
*   **Step 4:** Append `ch.lower()` to `chars`, then join everything with `"".join(chars)`.

**Example:**
*   **Input:** `"convertCamelCaseString"`
*   **Output:** `"convert_camel_case_string"`

---

### 63. Majority Element Finder
**The Problem:**
Given a list of size `n`, find the **majority element**—the element that appears strictly more than $\lfloor n / 2 \rfloor$ times. Assume one always exists.

**How to approach this (Prompt):**
*   **Step 1:** Use the **Boyer-Moore Voting Algorithm**: initialize `candidate = None` and `count = 0`.
*   **Step 2:** Loop through each `num` in `nums`.
*   **Step 3:** If `count == 0`, set `candidate = num`.
*   **Step 4:** Add `1` to `count` if `num == candidate`, else subtract `1`. Print `candidate` at the end.

**Example:**
*   **Input:** `[2, 2, 1, 1, 1, 2, 2]`
*   **Output:** `2`

---

### 64. Collatz Conjecture Step Counter
**The Problem:**
Given a positive integer `n`, count how many steps it takes to reach `1` following the Collatz rules: if `n` is even, divide it by `2`; if `n` is odd, multiply by `3` and add `1`.

**How to approach this (Prompt):**
*   **Step 1:** Initialize `steps = 0`.
*   **Step 2:** Start a `while n != 1` loop.
*   **Step 3:** Inside, check `if n % 2 == 0: n //= 2`, else `n = 3 * n + 1`.
*   **Step 4:** Increment `steps += 1` on each iteration and print `steps` once `n == 1`.

**Example:**
*   **Input:** `n = 6`
*   **Output:** `8` *(Sequence: $6 \rightarrow 3 \rightarrow 10 \rightarrow 5 \rightarrow 16 \rightarrow 8 \rightarrow 4 \rightarrow 2 \rightarrow 1$)*

---

### 65. Isomorphic Strings Checker
**The Problem:**
Given two strings `s` and `t` of equal length, determine if they are **isomorphic** (characters in `s` can be replaced one-to-one to get `t`, preserving order, with no two characters mapping to the same character).

**How to approach this (Prompt):**
*   **Step 1:** Check if `len(s) != len(t)` (return `False` if unequal).
*   **Step 2:** Pair up characters using `zip(s, t)` and convert to a `set`: `pairs = set(zip(s, t))`.
*   **Step 3:** Verify that the number of unique `(s_char, t_char)` pairs equals both `len(set(s))` and `len(set(t))`.
*   **Step 4:** Print the resulting boolean.

**Example:**
*   **Input:** `s = "egg"`, `t = "add"` -> **Output:** `True`
*   **Input:** `s = "foo"`, `t = "bar"` -> **Output:** `False`

---

### 66. Chunk a List into Equal-Sized Sublists
**The Problem:**
Given a list and a positive integer `size`, split the list into smaller sublists each of maximum length `size`.

**How to approach this (Prompt):**
*   **Step 1:** Initialize an empty list `chunks = []`.
*   **Step 2:** Use `range(0, len(items), size)` to step through the list in increments of `size`.
*   **Step 3:** Inside the loop, slice `items[i : i + size]` and append it to `chunks`.
*   **Step 4:** Print `chunks`.

**Example:**
*   **Input:** `items = [1, 2, 3, 4, 5, 6, 7]`, `size = 3`
*   **Output:** `[[1, 2, 3], [4, 5, 6], [7]]`

---

### 67. Binary to Decimal & Decimal to Binary (Without `bin()` or `int(x, 2)`)
**The Problem:**
Write two small routines: one that converts a positive decimal integer into a binary string, and another that converts a binary string back into an integer, without using `bin()` or `int(..., 2)`.

**How to approach this (Prompt):**
*   **Step 1:** For **Decimal to Binary**: repeatedly divide `n` by `2` in a `while n > 0` loop, prepending `str(n % 2)` to a result string and updating `n //= 2`.
*   **Step 2:** For **Binary to Decimal**: initialize `decimal = 0` and loop through each bit character in the binary string.
*   **Step 3:** On each bit, update `decimal = decimal * 2 + int(bit)`.
*   **Step 4:** Print both converted results.

**Example:**
*   **Input:** `13` -> **Binary Output:** `"1101"` -> **Decimal Output:** `13`

---

## Part 2: Intermediate Challenges (68–84)

### 68. Longest Palindromic Substring
**The Problem:**
Given a string `s`, find and return the longest contiguous substring inside `s` that is a palindrome.

**How to approach this (Prompt):**
*   **Step 1:** Write a helper function `expand(left, right)` that expands outward while `left >= 0`, `right < len(s)`, and `s[left] == s[right]`, returning `s[left + 1 : right]`.
*   **Step 2:** Loop `i` from `0` to `len(s) - 1`.
*   **Step 3:** Call `expand(i, i)` for odd-length palindromes and `expand(i, i + 1)` for even-length palindromes.
*   **Step 4:** Keep track of the longest string returned across all centers.

**Example:**
*   **Input:** `"babad"`
*   **Output:** `"bab"` *(or `"aba"`)*

---

### 69. Asteroid Collision Simulator
**The Problem:**
Given a list of integers representing asteroids in a row (absolute value = size, sign = direction: `+` right, `-` left), determine the state of the asteroids after all collisions. When two meet, the smaller explodes; if equal, both explode.

**How to approach this (Prompt):**
*   **Step 1:** Initialize an empty `stack = []`.
*   **Step 2:** Loop through each `ast` in `asteroids`. Use a `while` loop that triggers only when `stack` is non-empty, `ast < 0` (moving left), and `stack[-1] > 0` (moving right).
*   **Step 3:** Inside the `while` loop, compare `abs(ast)` with `stack[-1]`: if `stack[-1] < abs(ast)`, pop the stack and continue checking; if equal, pop the stack and `break`; if `stack[-1] > abs(ast)`, simply `break`.
*   **Step 4:** Use a `while...else` clause so `stack.append(ast)` only runs if the incoming asteroid survived all collisions.

**Example:**
*   **Input:** `[5, 10, -5]`
*   **Output:** `[5, 10]`

---

### 70. Evaluate Reverse Polish Notation (Postfix Calculator)
**The Problem:**
Evaluate the value of an arithmetic expression in Reverse Polish Notation (e.g., `["2", "1", "+", "3", "*"]`). Valid operators are `+`, `-`, `*`, and `/` (truncating toward zero).

**How to approach this (Prompt):**
*   **Step 1:** Create an empty `stack = []`.
*   **Step 2:** Loop through each `token` in the input list.
*   **Step 3:** If `token` is an operator, pop the top two operands (`b = stack.pop()`, `a = stack.pop()`), compute `a op b` (using `int(a / b)` for division toward zero), and push the result back.
*   **Step 4:** Otherwise, push `int(token)` onto `stack`. Return `stack[0]` at the end.

**Example:**
*   **Input:** `["4", "13", "5", "/", "+"]`
*   **Output:** `6` *(Explanation: $4 + (13 / 5) = 6$)*

---

### 71. Find All Anagrams in a String
**The Problem:**
Given two strings `s` and `p`, return a list of all **start indices** of `p`'s anagrams inside `s`.

**How to approach this (Prompt):**
*   **Step 1:** Create frequency counts `p_count` for `p` and `window_count` for the first `len(p)` characters of `s` (using `collections.Counter` or lists of size 26).
*   **Step 2:** Initialize `indices = [0]` if `p_count == window_count` else `[]`.
*   **Step 3:** Slide the window one character at a time from `i = len(p)` to `len(s) - 1`: add `s[i]` to `window_count` and decrement/remove `s[i - len(p)]`.
*   **Step 4:** Whenever `window_count == p_count`, append `i - len(p) + 1` to `indices`.

**Example:**
*   **Input:** `s = "cbaebabacd"`, `p = "abc"`
*   **Output:** `[0, 6]`

---

### 72. Set Matrix Zeroes In-Place
**The Problem:**
Given an `m x n` integer matrix, if an element is `0`, set its entire row and column to `0` **in-place**.

**How to approach this (Prompt):**
*   **Step 1:** Create two sets, `zero_rows = set()` and `zero_cols = set()`.
*   **Step 2:** Loop through every `(r, c)` in the grid; whenever `matrix[r][c] == 0`, add `r` to `zero_rows` and `c` to `zero_cols`.
*   **Step 3:** Do a second pass over every `(r, c)` in the grid.
*   **Step 4:** If `r in zero_rows or c in zero_cols`, set `matrix[r][c] = 0`.

**Example:**
*   **Input:** `[[1, 1, 1], [1, 0, 1], [1, 1, 1]]`
*   **Output:** `[[1, 0, 1], [0, 0, 0], [1, 0, 1]]`

---

### 73. Find Peak Element in $O(\log n)$ Time
**The Problem:**
A peak element is an element strictly greater than its neighbors. Given a list `nums`, find the index of **any** peak element in $O(\log n)$ time (assume `nums[-1] = nums[n] = -inf`).

**How to approach this (Prompt):**
*   **Step 1:** Initialize `left = 0` and `right = len(nums) - 1`.
*   **Step 2:** Loop `while left < right` and compute `mid = (left + right) // 2`.
*   **Step 3:** Compare `nums[mid]` with `nums[mid + 1]`. If `nums[mid] < nums[mid + 1]`, a peak must exist on the rising slope to the right, so set `left = mid + 1`.
*   **Step 4:** Otherwise, a peak exists at `mid` or to the left, so set `right = mid`. Return `left` when the pointers meet.

**Example:**
*   **Input:** `[1, 2, 1, 3, 5, 6, 4]`
*   **Output:** `5` *(Value `6` is a peak)*

---

### 74. Decode Encoded Strings (`3[a2[c]]`)
**The Problem:**
Given an encoded string like `"3[a2[c]]"`, return its decoded string `"accaccacc"`.

**How to approach this (Prompt):**
*   **Step 1:** Initialize `stack = []`, `curr_str = ""`, and `curr_num = 0`.
*   **Step 2:** Loop through each character `ch` in `s`. If `ch.isdigit()`, update `curr_num = curr_num * 10 + int(ch)`.
*   **Step 3:** If `ch == "["`, push `(curr_str, curr_num)` onto `stack`, then reset `curr_str = ""` and `curr_num = 0`.
*   **Step 4:** If `ch == "]"`, pop `(prev_str, num)` from `stack` and set `curr_str = prev_str + curr_str * num`. For regular letters, append `ch` to `curr_str`.

**Example:**
*   **Input:** `"2[abc]3[cd]ef"`
*   **Output:** `"abcabccdcdcdef"`

---

### 75. Subsets (Power Set) Generator
**The Problem:**
Given a list of unique integers `nums`, return all possible subsets (the power set) without duplicate subsets.

**How to approach this (Prompt):**
*   **Step 1:** Start with `subsets = [[]]`.
*   **Step 2:** Loop through each `num` in `nums`.
*   **Step 3:** For each existing subset currently in `subsets`, create a new subset `curr + [num]`.
*   **Step 4:** Extend `subsets` with all the newly created subsets and return `subsets`.

**Example:**
*   **Input:** `[1, 2, 3]`
*   **Output:** `[[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]`

---

### 76. Jump Game (Can Reach the End?)
**The Problem:**
Given a list of non-negative integers `nums` where each element represents your maximum jump length at that position, return `True` if you can reach the last index starting from index `0`.

**How to approach this (Prompt):**
*   **Step 1:** Initialize a greedy variable `max_reach = 0`.
*   **Step 2:** Loop through `i, jump` using `enumerate(nums)`.
*   **Step 3:** If `i > max_reach`, it means index `i` is unreachable—return `False` immediately.
*   **Step 4:** Update `max_reach = max(max_reach, i + jump)`. If the loop completes, return `True`.

**Example:**
*   **Input:** `[2, 3, 1, 1, 4]` -> **Output:** `True`
*   **Input:** `[3, 2, 1, 0, 4]` -> **Output:** `False`

---

### 77. Permutations of Distinct Numbers
**The Problem:**
Given a list of distinct integers `nums`, return all possible permutations in any order.

**How to approach this (Prompt):**
*   **Step 1:** Initialize `result = []` and write a recursive helper `backtrack(path, remaining)`.
*   **Step 2:** Base case: if `not remaining`, append `path` to `result` and return.
*   **Step 3:** Loop `i` from `0` to `len(remaining) - 1`.
*   **Step 4:** Recurse with `path + [remaining[i]]` and `remaining[:i] + remaining[i + 1:]`.

**Example:**
*   **Input:** `[1, 2, 3]`
*   **Output:** `[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]`

---

### 78. Koko Eating Bananas (Binary Search on Answer)
**The Problem:**
There are `n` piles of bananas and `h` hours before the guards return. Find the **minimum integer eating speed** `k` (bananas per hour) so that all piles can be eaten within `h` hours (each pile takes `ceil(pile / k)` hours).

**How to approach this (Prompt):**
*   **Step 1:** Set binary search bounds `left = 1` and `right = max(piles)`.
*   **Step 2:** While `left < right`, test `mid = (left + right) // 2`.
*   **Step 3:** Compute total hours needed at speed `mid`: `hours = sum((p + mid - 1) // mid for p in piles)`.
*   **Step 4:** If `hours <= h`, `mid` works, so try slower speeds (`right = mid`); otherwise, increase speed (`left = mid + 1`). Return `left`.

**Example:**
*   **Input:** `piles = [3, 6, 7, 11]`, `h = 8`
*   **Output:** `4`

---

### 79. Simplify Unix File Path
**The Problem:**
Given an absolute Unix-style file path (e.g., `"/a/./b/../../c/"`), simplify it to its canonical form (`"/c"`).

**How to approach this (Prompt):**
*   **Step 1:** Split the path by `"/"` into tokens and initialize an empty `stack = []`.
*   **Step 2:** Loop through each `part` in `path.split("/")`.
*   **Step 3:** Skip empty strings `""` and single dots `"."`. If `part == ".."`, pop from `stack` if it is non-empty.
*   **Step 4:** For valid directory names, append `part` to `stack`. Join with `"/" + "/".join(stack)`.

**Example:**
*   **Input:** `"/home//foo/../bar/"`
*   **Output:** `"/home/bar"`

---

### 80. House Robber (Non-Adjacent Max Sum)
**The Problem:**
Given a list of non-negative integers representing money in each house along a street, determine the maximum amount you can rob without robbing two **adjacent** houses.

**How to approach this (Prompt):**
*   **Step 1:** Initialize two rolling DP variables: `rob1 = 0` and `rob2 = 0`.
*   **Step 2:** Loop through each `money` amount in `nums`.
*   **Step 3:** Compute `new_rob = max(money + rob1, rob2)` (either rob this house plus `rob1`, or skip it and keep `rob2`).
*   **Step 4:** Shift `rob1 = rob2` and `rob2 = new_rob`. Return `rob2` after the loop.

**Example:**
*   **Input:** `[2, 7, 9, 3, 1]`
*   **Output:** `12` *(Explanation: $2 + 9 + 1 = 12$)*

---

### 81. Spiral Matrix Generator ($N \times N$)
**The Problem:**
Given a positive integer `n`, generate an `n x n` matrix filled with elements from `1` to $n^2$ in clockwise spiral order.

**How to approach this (Prompt):**
*   **Step 1:** Create an `n x n` grid of zeros and set boundaries `top = 0, bottom = n - 1, left = 0, right = n - 1`, plus `num = 1`.
*   **Step 2:** While `num <= n * n`, fill across the `top` row from `left` to `right`, incrementing `num` and then `top += 1`.
*   **Step 3:** Fill down the `right` column (`right -= 1`), across the `bottom` row (`bottom -= 1`), and up the `left` column (`left += 1`).
*   **Step 4:** Return the populated matrix.

**Example:**
*   **Input:** `n = 3`
*   **Output:** `[[1, 2, 3], [8, 9, 4], [7, 6, 5]]`

---

### 82. Combination Sum (Unlimited Reuse)
**The Problem:**
Given a list of distinct positive integers `candidates` and a `target`, return all unique combinations of `candidates` where the chosen numbers sum to `target` (each number may be chosen an unlimited number of times).

**How to approach this (Prompt):**
*   **Step 1:** Initialize `result = []` and write a recursive helper `backtrack(start_idx, current_combo, remaining)`.
*   **Step 2:** If `remaining == 0`, append a copy of `current_combo` to `result` and return; if `remaining < 0`, return immediately.
*   **Step 3:** Loop `i` from `start_idx` to `len(candidates) - 1`.
*   **Step 4:** Append `candidates[i]`, recurse with `(i, current_combo, remaining - candidates[i])` (passing `i` so it can be reused), and `.pop()` afterward.

**Example:**
*   **Input:** `candidates = [2, 3, 6, 7]`, `target = 7`
*   **Output:** `[[2, 2, 3], [7]]`

---

### 83. Rotting Oranges (Multi-Source BFS)
**The Problem:**
In an `m x n` grid (`0` = empty, `1` = fresh orange, `2` = rotten orange), every minute any fresh orange adjacent to a rotten orange becomes rotten. Return the minimum minutes until no fresh oranges remain, or `-1` if impossible.

**How to approach this (Prompt):**
*   **Step 1:** Scan the grid to push all initial rotten `(r, c)` coordinates into a `deque` and count `fresh` oranges.
*   **Step 2:** Run a `while queue and fresh > 0` loop, incrementing `minutes += 1` at the start of each level.
*   **Step 3:** Process all items currently in `queue` (`for _ in range(len(queue)):`), rotting any adjacent fresh oranges, decrementing `fresh`, and pushing their coordinates.
*   **Step 4:** Return `minutes` if `fresh == 0` else `-1`.

**Example:**
*   **Input:** `[[2, 1, 1], [1, 1, 0], [0, 1, 1]]`
*   **Output:** `4`

---

### 84. Gas Station Circular Route
**The Problem:**
There are `n` gas stations along a circular route where station `i` gives `gas[i]` fuel and it costs `cost[i]` fuel to reach station `i + 1`. Return the starting station's index if you can travel around the circuit once, otherwise `-1`.

**How to approach this (Prompt):**
*   **Step 1:** If `sum(gas) < sum(cost)`, a full circuit is impossible—return `-1` immediately.
*   **Step 2:** Initialize `tank = 0` and `start_index = 0`.
*   **Step 3:** Loop `i` from `0` to `len(gas) - 1` and add `gas[i] - cost[i]` to `tank`.
*   **Step 4:** Whenever `tank < 0`, reset `tank = 0` and set `start_index = i + 1`. Return `start_index` at the end.

**Example:**
*   **Input:** `gas = [1, 2, 3, 4, 5]`, `cost = [3, 4, 5, 1, 2]`
*   **Output:** `3`

---

## Part 3: Advanced Challenges (85–100)

### 85. Largest Rectangle in Histogram
**The Problem:**
Given a list of integers `heights` representing histogram bar heights of width `1`, find the area of the **largest rectangle** that can be formed inside the histogram.

**How to approach this (Prompt):**
*   **Step 1:** Use a monotonically increasing `stack = []` storing `(start_index, height)` pairs, and initialize `max_area = 0`.
*   **Step 2:** Loop through `i, h` in `enumerate(heights + [0])` (appending a trailing `0` forces all remaining bars on the stack to flush at the end).
*   **Step 3:** While `stack` is non-empty and `stack[-1][1] > h`, pop `(idx, height)`, update `max_area = max(max_area, height * (i - idx))`, and update `start = idx`.
*   **Step 4:** Push `(start, h)` onto `stack` and return `max_area`.

**Example:**
*   **Input:** `[2, 1, 5, 6, 2, 3]`
*   **Output:** `10` *(Formed by bars of height 5 and 6 across width 2)*

---

### 86. Longest Common Subsequence (LCS)
**The Problem:**
Given two strings `text1` and `text2`, return the length of their **longest common subsequence** (characters appearing in the same relative order, not necessarily contiguous).

**How to approach this (Prompt):**
*   **Step 1:** Create a 2D DP table `dp` of size `(m + 1) x (n + 1)` initialized to `0`.
*   **Step 2:** Loop `i` from `1` to `m` and `j` from `1` to `n`.
*   **Step 3:** If `text1[i - 1] == text2[j - 1]`, set `dp[i][j] = 1 + dp[i - 1][j - 1]`.
*   **Step 4:** Otherwise, set `dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])`. Return `dp[m][n]`.

**Example:**
*   **Input:** `text1 = "abcde"`, `text2 = "ace"`
*   **Output:** `3`

---

### 87. Trie (Prefix Tree) Implementation
**The Problem:**
Implement a `Trie` class with three methods: `insert(word)`, `search(word)` (returns `True` if the exact word exists), and `startsWith(prefix)` (returns `True` if any inserted word starts with `prefix`).

**How to approach this (Prompt):**
*   **Step 1:** Represent each Trie node as a dictionary containing a `children = {}` map and an `is_end = False` boolean flag.
*   **Step 2:** In `insert(word)`, walk character by character from the root, creating missing child nodes as needed, and mark `node.is_end = True` on the final character.
*   **Step 3:** Write a helper `_traverse(text)` that walks down the Trie and returns the final node (or `None` if any character path is missing).
*   **Step 4:** `search(word)` returns `node is not None and node.is_end`; `startsWith(prefix)` returns `node is not None`.

**Example:**
*   **Input:** `insert("apple")`, `search("apple")` -> `True`, `search("app")` -> `False`, `startsWith("app")` -> `True`

---

### 88. Alien Dictionary (Topological Order of Characters)
**The Problem:**
Given a sorted list of words from an alien language using the English alphabet, deduce a valid ordering of characters in that alien language (or return `""` if the order is invalid/cyclic).

**How to approach this (Prompt):**
*   **Step 1:** Initialize an adjacency map `adj = {c: set() for w in words for c in w}` and `in_degree = {c: 0 for c in adj}`.
*   **Step 2:** Compare adjacent pairs `(w1, w2)`: if `len(w1) > len(w2)` and `w1.startswith(w2)`, return `""` (invalid order). Otherwise, find the first differing index `j` and add directed edge `w1[j] -> w2[j]`.
*   **Step 3:** Run Kahn's Topological Sort (BFS) starting with all characters whose `in_degree == 0`.
*   **Step 4:** Join the popped characters; if the result length equals `len(adj)`, return it, else return `""`.

**Example:**
*   **Input:** `["wrt", "wrf", "er", "ett", "rftt"]`
*   **Output:** `"wertf"`

---

### 89. Union-Find: Number of Connected Components in an Undirected Graph
**The Problem:**
Given `n` nodes labeled `0` to `n - 1` and a list of undirected `edges`, find the number of connected components using the **Disjoint Set Union (Union-Find)** data structure.

**How to approach this (Prompt):**
*   **Step 1:** Initialize `parent = list(range(n))` and `components = n`.
*   **Step 2:** Write `find(x)` with path compression: `while parent[x] != x: parent[x] = parent[parent[x]]; x = parent[x]`, returning `x`.
*   **Step 3:** Write `union(a, b)`: find `root_a` and `root_b`. If they differ, set `parent[root_b] = root_a` and decrement `components -= 1`.
*   **Step 4:** Call `union(u, v)` for every edge and return `components`.

**Example:**
*   **Input:** `n = 5`, `edges = [[0, 1], [1, 2], [3, 4]]`
*   **Output:** `2`

---

### 90. Find Median from a Data Stream
**The Problem:**
Design a `MedianFinder` class supporting `addNum(num)` and `findMedian()` in $O(\log n)$ and $O(1)$ time respectively as numbers arrive continuously.

**How to approach this (Prompt):**
*   **Step 1:** Maintain two heaps: `small` (a **max-heap** storing the smaller half, simulated by negating numbers in Python's `heapq`) and `large` (a **min-heap** storing the larger half).
*   **Step 2:** In `addNum(num)`, push `-num` to `small`, then pop the largest from `small` and push it to `large` so ordering is preserved.
*   **Step 3:** If `len(large) > len(small)`, pop the smallest from `large` and push its negation back to `small` so `small` is at most 1 element larger than `large`.
*   **Step 4:** In `findMedian()`, return `-small[0]` if `len(small) > len(large)`, else `(-small[0] + large[0]) / 2.0`.

**Example:**
*   **Input:** `addNum(1)`, `addNum(2)`, `findMedian()` -> `1.5`, `addNum(3)`, `findMedian()` -> `2.0`

---

### 91. Word Break (Dictionary Segmentation)
**The Problem:**
Given a string `s` and a list of dictionary words `wordDict`, return `True` if `s` can be segmented into a space-separated sequence of one or more dictionary words.

**How to approach this (Prompt):**
*   **Step 1:** Convert `wordDict` to a `word_set` and create `dp = [False] * (len(s) + 1)` with `dp[0] = True`.
*   **Step 2:** Loop `i` from `1` to `len(s)`.
*   **Step 3:** Inner loop `j` from `0` to `i - 1`: if `dp[j]` is `True` and `s[j:i] in word_set`, set `dp[i] = True` and `break`.
*   **Step 4:** Return `dp[len(s)]`.

**Example:**
*   **Input:** `s = "applepenapple"`, `wordDict = ["apple", "pen"]`
*   **Output:** `True`

---

### 92. Burst Balloons (Interval Dynamic Programming)
**The Problem:**
You are given `n` balloons indexed `0` to `n - 1`, each painted with a number in `nums`. Bursting balloon `i` earns `nums[i - 1] * nums[i] * nums[i + 1]` coins (out-of-bounds indices count as `1`). Find the maximum coins you can collect.

**How to approach this (Prompt):**
*   **Step 1:** Pad the array: `vals = [1] + nums + [1]`, and create an `(n + 2) x (n + 2)` DP table `dp` initialized to `0`.
*   **Step 2:** Think in reverse—choose which balloon `k` is the **last** to burst inside open interval `(left, right)`.
*   **Step 3:** Loop interval `length` from `2` to `n + 1`, `left` from `0` to `n + 1 - length`, and `right = left + length`.
*   **Step 4:** For each `k` between `left + 1` and `right - 1`, update `dp[left][right] = max(dp[left][right], vals[left] * vals[k] * vals[right] + dp[left][k] + dp[k][right])`. Return `dp[0][n + 1]`.

**Example:**
*   **Input:** `[3, 1, 5, 8]`
*   **Output:** `167`

---

### 93. Sudoku Solver
**The Problem:**
Write a program to solve a standard `9 x 9` Sudoku puzzle by filling empty cells (`'.'`) using backtracking.

**How to approach this (Prompt):**
*   **Step 1:** Precompute sets `rows[9]`, `cols[9]`, and `boxes[9]` (where `box_idx = (r // 3) * 3 + (c // 3)`) from existing digits, and collect all empty `(r, c)` coordinates into a list `empties`.
*   **Step 2:** Write `backtrack(idx)`: if `idx == len(empties)`, all cells are filled—return `True`.
*   **Step 3:** At `(r, c) = empties[idx]`, loop digits `'1'` through `'9'`. If a digit is absent from `rows[r]`, `cols[c]`, and `boxes[box_idx]`, place it and add it to the three sets.
*   **Step 4:** Recurse `if backtrack(idx + 1): return True`; otherwise undo the placement (backtrack) and try the next digit.

**Example:**
*   **Input:** Partially filled `9 x 9` board -> **Output:** Valid completed `9 x 9` board.

---

### 94. Regular Expression Matching (`.` and `*`)
**The Problem:**
Implement regex matching with support for `'.'` (matches any single character) and `'*'` (matches zero or more of the preceding element) covering the entire input string `s`.

**How to approach this (Prompt):**
*   **Step 1:** Use top-down memoization (`@functools.lru_cache(None)`) on `dp(i, j)` representing whether `s[i:]` matches `p[j:]`.
*   **Step 2:** Base case: if `j == len(p)`, return `i == len(s)`.
*   **Step 3:** Check `first_match = i < len(s) and p[j] in {s[i], '.'}`.
*   **Step 4:** If `j + 1 < len(p) and p[j + 1] == '*'`, return `dp(i, j + 2) or (first_match and dp(i + 1, j))`; otherwise return `first_match and dp(i + 1, j + 1)`.

**Example:**
*   **Input:** `s = "aab"`, `p = "c*a*b"`
*   **Output:** `True`

---

### 95. Task Scheduler With Cooldown
**The Problem:**
Given a list of CPU tasks (letters) and a non-negative cooldown `n` between identical tasks, return the minimum number of intervals the CPU needs to finish all tasks.

**How to approach this (Prompt):**
*   **Step 1:** Count task frequencies using `Counter(tasks)`. Find `max_freq = max(counts.values())`.
*   **Step 2:** Count how many tasks share that maximum frequency: `max_count = list(counts.values()).count(max_freq)`.
*   **Step 3:** Calculate the frame size formed by the most frequent tasks: `intervals = (max_freq - 1) * (n + 1) + max_count`.
*   **Step 4:** Return `max(len(tasks), intervals)` (since extra tasks simply fill idle slots or expand beyond them with zero idle time).

**Example:**
*   **Input:** `tasks = ["A", "A", "A", "B", "B", "B"]`, `n = 2`
*   **Output:** `8` *(Sequence: `A -> B -> idle -> A -> B -> idle -> A -> B`)*

---

### 96. Cheapest Flights Within K Stops (Bellman-Ford / BFS)
**The Problem:**
Given `n` cities, directed flights `[from, to, price]`, `src`, `dst`, and `k`, find the cheapest price from `src` to `dst` with **at most `k` stops**. Return `-1` if no route exists.

**How to approach this (Prompt):**
*   **Step 1:** Initialize `prices = [float('inf')] * n` with `prices[src] = 0`.
*   **Step 2:** Run a loop `k + 1` times (representing at most `k + 1` flight edges).
*   **Step 3:** Inside each iteration, make a copy `temp_prices = prices[:]` so edges aren't chained within the same stop tier.
*   **Step 4:** For every `[u, v, cost]` in `flights`, if `prices[u] + cost < temp_prices[v]`, update `temp_prices[v] = prices[u] + cost`. Assign `prices = temp_prices` and return `prices[dst]` (or `-1` if infinity).

**Example:**
*   **Input:** `n = 4`, `flights = [[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]]`, `src = 0`, `dst = 3`, `k = 1`
*   **Output:** `700`

---

### 97. Longest Increasing Path in a Matrix
**The Problem:**
Given an `m x n` integer matrix, return the length of the **longest strictly increasing path** moving up, down, left, or right.

**How to approach this (Prompt):**
*   **Step 1:** Create a memoization dictionary or 2D array `memo` storing the longest path starting from each cell `(r, c)`.
*   **Step 2:** Define `dfs(r, c)`: if `(r, c)` is already in `memo`, return `memo[(r, c)]`.
*   **Step 3:** Explore all 4 neighbors `(nr, nc)` that are inside bounds and satisfy `matrix[nr][nc] > matrix[r][c]`, tracking `best = max(best, 1 + dfs(nr, nc))`.
*   **Step 4:** Store `memo[(r, c)] = best` and return the maximum `dfs(r, c)` across all cells.

**Example:**
*   **Input:** `[[9, 9, 4], [6, 6, 8], [2, 1, 1]]`
*   **Output:** `4` *(Path: `1 -> 2 -> 6 -> 9`)*

---

### 98. Shortest Path in a Binary Matrix (8-Directional BFS)
**The Problem:**
Given an `n x n` binary grid (`0` = open, `1` = blocked), find the length of the shortest clear path from top-left `(0, 0)` to bottom-right `(n - 1, n - 1)` moving in **8 directions** (including diagonals). Return `-1` if blocked.

**How to approach this (Prompt):**
*   **Step 1:** If `grid[0][0] == 1` or `grid[n - 1][n - 1] == 1`, return `-1`.
*   **Step 2:** Initialize a BFS `deque([(0, 0, 1)])` and mark `grid[0][0] = 1` as visited.
*   **Step 3:** Pop `(r, c, dist)`: if `r == n - 1 and c == n - 1`, return `dist`.
*   **Step 4:** Loop over all 8 neighbors `(nr, nc)`: if in bounds and `grid[nr][nc] == 0`, mark `grid[nr][nc] = 1` and enqueue `(nr, nc, dist + 1)`.

**Example:**
*   **Input:** `[[0, 0, 0], [1, 1, 0], [1, 1, 0]]`
*   **Output:** `4`

---

### 99. Count of Smaller Numbers After Self (Merge Sort / Fenwick Tree)
**The Problem:**
Given an integer list `nums`, return a list `counts` where `counts[i]` is the number of smaller elements to the **right** of `nums[i]`, solved in $O(n \log n)$ time.

**How to approach this (Prompt):**
*   **Step 1:** Pair each number with its original index: `indexed = list(enumerate(nums))` and initialize `counts = [0] * len(nums)`.
*   **Step 2:** Write a recursive `merge_sort(arr)` function that splits `arr` in half and sorts left and right halves in **descending** or **ascending** order.
*   **Step 3:** During the merge step (sorting ascending), whenever you pick an element `(orig_idx, val)` from the **left** half, add `right_picked_count` (how many smaller elements from the right half were already placed before it) to `counts[orig_idx]`.
*   **Step 4:** Return `counts` after `merge_sort` finishes.

**Example:**
*   **Input:** `[5, 2, 6, 1]`
*   **Output:** `[2, 1, 1, 0]`

---

### 100. Skyscraper / Skyline Outline Problem
**The Problem:**
Given the locations and heights of rectangular buildings `[left, right, height]`, return the key points `(x, y)` that form the outer **skyline contour** from left to right.

**How to approach this (Prompt):**
*   **Step 1:** Create critical events for every building: `(left, -height, right)` for start edges (negative height sorts taller buildings first) and `(right, 0, 0)` for end edges, then sort all events by `x`.
*   **Step 2:** Maintain a max-heap `live_buildings = [(0, float('inf'))]` storing `(-height, right_edge)` and a `result = [[0, 0]]` list.
*   **Step 3:** Loop through `(x, neg_h, r)`: first pop any buildings from the heap whose `right_edge <= x`. If `neg_h != 0`, push `(neg_h, r)` onto the heap.
*   **Step 4:** Check the current tallest active height `curr_max = -live_buildings[0][0]`. If `curr_max != result[-1][1]`, append `[x, curr_max]` to `result`. Return `result[1:]`.

**Example:**
*   **Input:** `[[2, 9, 10], [3, 7, 15], [5, 12, 12]]`
*   **Output:** `[[2, 10], [3, 15], [7, 12], [12, 0]]`