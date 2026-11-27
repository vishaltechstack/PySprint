# 50 More Python Programming Challenges (101–150: Basic to Advanced)

A third curated collection of 50 unique Python programming challenges progressing from foundational syntax to advanced algorithms and data structures. Each challenge includes a clear problem statement, an easy-to-understand step-by-step prompt, and an example—without giving away the code solution.

## Part 1: Basic Challenges (101–117)

### 101. Perfect Number Checker

**The Problem:**
Write a program that takes a positive integer and checks if it is a **perfect number**—a number that is equal to the sum of its proper positive divisors (all divisors excluding the number itself).

**How to approach this (Prompt):**

* **Step 1:** Read the integer `n`. If `n <= 1`, print `False` immediately.
* **Step 2:** Initialize `divisor_sum = 1` (since `1` is always a proper divisor for `n > 1`).
* **Step 3:** Loop `d` from `2` up to `int(n ** 0.5) + 1`. Whenever `n % d == 0`, add both `d` and `n // d` to `divisor_sum` (avoiding double-counting if `d * d == n`).
* **Step 4:** Print `divisor_sum == n`.

**Example:**

* **Input:** `28`
* **Output:** `True` *(Explanation:* $1 + 2 + 4 + 7 + 14 = 28$*)*

### 102. Longest Word in a Sentence

**The Problem:**
Given a sentence string, find and print the **longest word** (ignoring trailing punctuation). If there is a tie, return the first longest word encountered.

**How to approach this (Prompt):**

* **Step 1:** Split the sentence into words using `.split()`.
* **Step 2:** Initialize `longest = ""`.
* **Step 3:** Loop through each word, stripping punctuation with `.strip(".,!?;:")`.
* **Step 4:** If `len(cleaned_word) > len(longest)`, update `longest = cleaned_word`. Print `longest` after the loop.

**Example:**

* **Input:** `"Python programming builds strong algorithmic thinking!"`
* **Output:** `"programming"`

### 103. Temperature Converter Utility

**The Problem:**
Write a program that takes a temperature string ending in `'C'` or `'F'` (e.g., `"100C"` or `"77F"`) and converts it to the other unit rounded to 1 decimal place.

**How to approach this (Prompt):**

* **Step 1:** Extract the unit using `temp_str[-1].upper()` and the numeric value using `float(temp_str[:-1])`.
* **Step 2:** If the unit is `'C'`, convert to Fahrenheit using $F = (C \times \frac{9}{5}) + 32$.
* **Step 3:** If the unit is `'F'`, convert to Celsius using $C = (F - 32) \times \frac{5}{9}$.
* **Step 4:** Format and print the converted value with its new unit suffix using `round(result, 1)`.

**Example:**

* **Input:** `"100C"` -> **Output:** `"212.0F"`
* **Input:** `"77F"` -> **Output:** `"25.0C"`

### 104. Count Bits Set to 1 (Hamming Weight)

**The Problem:**
Given a non-negative integer, count how many `1`s appear in its binary representation without converting it to a string.

**How to approach this (Prompt):**

* **Step 1:** Initialize `ones = 0`.
* **Step 2:** Start a `while n > 0` loop.
* **Step 3:** Add `n & 1` (bitwise AND with `1`, which extracts the lowest bit) to `ones`.
* **Step 4:** Right-shift `n >>= 1` to discard the checked bit and repeat until `n == 0`.

**Example:**

* **Input:** `11` *(Binary: `1011`)*
* **Output:** `3`

### 105. Symmetric Difference of Two Lists

**The Problem:**
Given two lists of integers, return a sorted list of elements that appear in **either** list, but **not** in both.

**How to approach this (Prompt):**

* **Step 1:** Convert both lists to Python `set`s (`s1` and `s2`).
* **Step 2:** Use the symmetric difference operator `^` (`diff = s1 ^ s2`).
* **Step 3:** Convert `diff` back into a sorted list using `sorted(list(diff))`.
* **Step 4:** Print the sorted list.

**Example:**

* **Input:** `list1 = [1, 2, 3, 4]`, `list2 = [3, 4, 5, 6]`
* **Output:** `[1, 2, 5, 6]`

### 106. Acronyms Generator

**The Problem:**
Write a program that takes a multi-word phrase and generates an uppercase acronym from the first letter of each word (ignoring common stop words `"of"`, `"and"`, `"the"`).

**How to approach this (Prompt):**

* **Step 1:** Define a set of ignored words: `stop_words = {"of", "and", "the"}`.
* **Step 2:** Split the input phrase into lowercase words using `.lower().split()`.
* **Step 3:** Collect `word[0].upper()` for each word not in `stop_words`.
* **Step 4:** Join the letters with `"".join(...)` and print the acronym.

**Example:**

* **Input:** `"National Aeronautics and Space Administration"`
* **Output:** `"NASA"`

### 107. Find All Duplicates in a List

**The Problem:**
Given a list of integers, return a sorted list of all elements that appear **more than once**.

**How to approach this (Prompt):**

* **Step 1:** Create two empty sets: `seen = set()` and `duplicates = set()`.
* **Step 2:** Loop through each `num` in `nums`.
* **Step 3:** If `num` is already in `seen`, add it to `duplicates`; otherwise, add it to `seen`.
* **Step 4:** Print `sorted(list(duplicates))`.

**Example:**

* **Input:** `[4, 3, 2, 7, 8, 2, 3, 1]`
* **Output:** `[2, 3]`

### 108. Pascal's Triangle Row Generator

**The Problem:**
Given a non-negative integer `rowIndex`, return the `rowIndex`-th (0-indexed) row of Pascal's Triangle.

**How to approach this (Prompt):**

* **Step 1:** Start with `row = [1]`.
* **Step 2:** Loop `r` from `1` to `rowIndex`.
* **Step 3:** Build the next row by summing adjacent pairs of the previous row (`[row[i] + row[i + 1] for i in range(len(row) - 1)]`) and padding with `1` at both ends (`[1] + ... + [1]`).
* **Step 4:** Print `row` after the outer loop completes.

**Example:**

* **Input:** `rowIndex = 4`
* **Output:** `[1, 4, 6, 4, 1]`

### 109. Matrix Transpose (Rectangular $M \times N$)

**The Problem:**
Given an `m x n` 2D list (which may not be square), return its **transpose** (an `n x m` matrix where rows become columns).

**How to approach this (Prompt):**

* **Step 1:** Find `rows = len(matrix)` and `cols = len(matrix[0])`.
* **Step 2:** Create a new `cols x rows` matrix filled with zeros: `[[0] * rows for _ in range(cols)]`.
* **Step 3:** Loop `r` from `0` to `rows - 1` and `c` from `0` to `cols - 1`.
* **Step 4:** Assign `transposed[c][r] = matrix[r][c]` and return `transposed`.

**Example:**

* **Input:** `[[1, 2, 3], [4, 5, 6]]`
* **Output:** `[[1, 4], [2, 5], [3, 6]]`

### 110. Valid Mountain Array

**The Problem:**
Given a list of integers `arr`, return `True` if and only if it is a valid **mountain array**: `len(arr) >= 3`, strictly increases up to a single peak index `i`, and then strictly decreases after `i`.

**How to approach this (Prompt):**

* **Step 1:** Store `n = len(arr)` and initialize a pointer `i = 0`.
* **Step 2:** Walk uphill: `while i + 1 < n and arr[i] < arr[i + 1]: i += 1`.
* **Step 3:** Verify the peak isn't at the very start or very end (`if i == 0 or i == n - 1: return False`).
* **Step 4:** Walk downhill: `while i + 1 < n and arr[i] > arr[i + 1]: i += 1`. Return `i == n - 1`.

**Example:**

* **Input:** `[0, 3, 2, 1]` -> **Output:** `True`
* **Input:** `[3, 5, 5]` -> **Output:** `False`

### 111. Longest Common Prefix

**The Problem:**
Write a function to find the longest common prefix string amongst a list of strings. If there is no common prefix, return `""`.

**How to approach this (Prompt):**

* **Step 1:** If the list is empty, return `""`. Otherwise, start with `prefix = strs[0]`.
* **Step 2:** Loop through each remaining string `s` in `strs[1:]`.
* **Step 3:** Run a `while not s.startswith(prefix)` loop: inside it, shorten `prefix = prefix[:-1]` by dropping the last character.
* **Step 4:** If `prefix` becomes empty, return `""`; otherwise return `prefix` after checking all words.

**Example:**

* **Input:** `["flower", "flow", "flight"]`
* **Output:** `"fl"`

### 112. Check If Two Strings Are Rotations

**The Problem:**
Given two strings `s1` and `s2`, check if `s2` is a rotated version of `s1` (e.g., `"waterbottle"` rotated becomes `"erbottlewat"`).

**How to approach this (Prompt):**

* **Step 1:** Check if `len(s1) != len(s2)`—if unequal, print `False` immediately.
* **Step 2:** Concatenate `s1` with itself: `doubled = s1 + s1`.
* **Step 3:** Check if `s2 in doubled` (every possible rotation of `s1` appears as a contiguous substring inside `s1 + s1`).
* **Step 4:** Print the boolean result.

**Example:**

* **Input:** `s1 = "abcde"`, `s2 = "cdeab"`
* **Output:** `True`

### 113. Squares of a Sorted Array ($O(n)$ Two-Pointer)

**The Problem:**
Given an integer list `nums` sorted in non-decreasing order (including negative numbers), return a list of the squares of each number also sorted in non-decreasing order in $O(n)$ time.

**How to approach this (Prompt):**

* **Step 1:** Initialize `result = [0] * len(nums)`, `left = 0`, `right = len(nums) - 1`, and `pos = len(nums) - 1`.
* **Step 2:** Loop `while left <= right`.
* **Step 3:** Compare `abs(nums[left])` and `abs(nums[right])`. Place the square of the larger absolute value at `result[pos]` and move that pointer inward.
* **Step 4:** Decrement `pos -= 1` each step and return `result`.

**Example:**

* **Input:** `[-4, -1, 0, 3, 10]`
* **Output:** `[0, 1, 9, 16, 100]`

### 114. Excel Column Title to Number

**The Problem:**
Given a string `columnTitle` representing an Excel spreadsheet column (e.g., `"A"` -> `1`, `"Z"` -> `26`, `"AA"` -> `27`), return its corresponding column number.

**How to approach this (Prompt):**

* **Step 1:** Initialize `result = 0`.
* **Step 2:** Loop through each character `ch` in `columnTitle`.
* **Step 3:** Convert `ch` to its 1–26 value using `val = ord(ch) - ord('A') + 1`.
* **Step 4:** Update `result = result * 26 + val` (base-26 conversion) and return `result`.

**Example:**

* **Input:** `"ZY"`
* **Output:** `701`

### 115. Reverse Vowels Only in a String

**The Problem:**
Given a string `s`, reverse only all the vowels (`a, e, i, o, u`, both cases) in the string and leave consonants and symbols in their original spots.

**How to approach this (Prompt):**

* **Step 1:** Convert `s` into a mutable list `chars = list(s)` and define `vowels = set("aeiouAEIOU")`.
* **Step 2:** Set two pointers `left = 0` and `right = len(chars) - 1`.
* **Step 3:** While `left < right`, advance `left` until `chars[left] in vowels` and decrement `right` until `chars[right] in vowels`.
* **Step 4:** Swap `chars[left]` and `chars[right]`, move both pointers inward, and return `"".join(chars)`.

**Example:**

* **Input:** `"IceCreAm"`
* **Output:** `"AceCreIm"`

### 116. Single Number (Bitwise XOR)

**The Problem:**
Given a non-empty list of integers where every element appears **twice** except for one, find that single unique element in $O(n)$ time and $O(1)$ extra space.

**How to approach this (Prompt):**

* **Step 1:** Initialize `unique = 0`.
* **Step 2:** Loop through every `num` in `nums`.
* **Step 3:** Apply the bitwise XOR operator (`unique ^= num`)—identical pairs cancel out to `0`, leaving only the single number.
* **Step 4:** Print `unique`.

**Example:**

* **Input:** `[4, 1, 2, 1, 2]`
* **Output:** `4`

### 117. Summary Ranges

**The Problem:**
Given a sorted unique integer list `nums`, return the smallest sorted list of strings representing contiguous ranges (`"a->b"` if `a != b`, or `"a"` if single).

**How to approach this (Prompt):**

* **Step 1:** Initialize `ranges = []` and index `i = 0`.
* **Step 2:** Loop `while i < len(nums)` and record `start = nums[i]`.
* **Step 3:** Use an inner loop `while i + 1 < len(nums) and nums[i + 1] == nums[i] + 1: i += 1` to advance to the end of the consecutive streak.
* **Step 4:** Append `f"{start}->{nums[i]}"` if `start != nums[i]` else `str(start)`, increment `i += 1`, and return `ranges`.

**Example:**

* **Input:** `[0, 1, 2, 4, 5, 7]`
* **Output:** `["0->2", "4->5", "7"]`

## Part 2: Intermediate Challenges (118–134)

### 118. Longest Repeating Character Replacement

**The Problem:**
Given a string `s` of uppercase English letters and an integer `k`, you can replace at most `k` characters with any other letter. Return the length of the longest substring containing the same letter you can achieve.

**How to approach this (Prompt):**

* **Step 1:** Maintain a sliding window `[left, right]`, a frequency dictionary `counts = {}`, and `max_freq = 0`.
* **Step 2:** Expand `right`, incrementing `counts[s[right]]` and updating `max_freq = max(max_freq, counts[s[right]])`.
* **Step 3:** Check if the number of replacements needed (`(right - left + 1) - max_freq`) exceeds `k`. If so, decrement `counts[s[left]]` and advance `left += 1`.
* **Step 4:** Track `max_len = max(max_len, right - left + 1)` and return `max_len`.

**Example:**

* **Input:** `s = "AABABBA"`, `k = 1`
* **Output:** `4` *(Replace one `'B'` to get `"AAAA"`)*

### 119. Car Fleet

**The Problem:**
`n` cars are heading toward a `target` mile marker with given `position` and `speed` lists. A faster car catches up to a slower car ahead and travels together at the slower car's speed as a **car fleet**. Return how many car fleets arrive at `target`.

**How to approach this (Prompt):**

* **Step 1:** Pair `(pos, spd)` for each car and sort in **descending** order of starting position (closest to `target` first).
* **Step 2:** Initialize an empty `stack = []` storing arrival times of fleets.
* **Step 3:** For each `(pos, spd)`, calculate `time = (target - pos) / spd`.
* **Step 4:** If `not stack` or `time > stack[-1]`, push `time` onto `stack` (otherwise it merges into the fleet ahead). Return `len(stack)`.

**Example:**

* **Input:** `target = 12`, `position = [10, 8, 0, 5, 3]`, `speed = [2, 4, 1, 1, 3]`
* **Output:** `3`

### 120. Find Minimum in Rotated Sorted Array

**The Problem:**
Given a rotated sorted array of unique elements (e.g., `[3, 4, 5, 1, 2]`), find the **minimum element** in $O(\log n)$ time.

**How to approach this (Prompt):**

* **Step 1:** Set `left = 0` and `right = len(nums) - 1`.
* **Step 2:** Loop `while left < right` and calculate `mid = (left + right) // 2`.
* **Step 3:** Compare `nums[mid]` with `nums[right]`: if `nums[mid] > nums[right]`, the pivot (minimum) lies strictly to the right, so set `left = mid + 1`.
* **Step 4:** Otherwise, the minimum is at `mid` or to the left, so set `right = mid`. Return `nums[left]`.

**Example:**

* **Input:** `[4, 5, 6, 7, 0, 1, 2]`
* **Output:** `0`

### 121. Pacific Atlantic Water Flow

**The Problem:**
Given an `m x n` matrix of heights where the Pacific Ocean touches the top/left edges and the Atlantic touches the bottom/right edges, return all coordinates `(r, c)` from which rainwater can flow downhill (or equal height) to **both** oceans.

**How to approach this (Prompt):**

* **Step 1:** Reverse the flow—run DFS/BFS **uphill** (`next_height >= curr_height`) starting from all Pacific border cells into a `pacific` set, and from all Atlantic border cells into an `atlantic` set.
* **Step 2:** Write `dfs(r, c, visited)`: add `(r, c)` to `visited` and explore 4 neighbors that are unvisited and have `heights[nr][nc] >= heights[r][c]`.
* **Step 3:** Trigger `dfs` along top/left edges for `pacific`, and bottom/right edges for `atlantic`.
* **Step 4:** Return `list(pacific & atlantic)` (the intersection of reachable cells).

**Example:**

* **Input:** `[[1,2,2,3,5],[3,2,3,4,4],[2,4,5,3,1],[6,7,1,4,5],[5,1,1,2,4]]`
* **Output:** `[[0,4],[1,3],[1,4],[2,2],[3,0],[3,1],[4,0]]`

### 122. Letter Combinations of a Phone Number

**The Problem:**
Given a string containing digits from `'2'`–`'9'`, return all possible letter combinations that the number could represent on a classic telephone keypad.

**How to approach this (Prompt):**

* **Step 1:** If `digits` is empty, return `[]`. Define a mapping dictionary `phone = {'2': 'abc', '3': 'def', ..., '9': 'wxyz'}`.
* **Step 2:** Write a recursive helper `backtrack(index, path)`.
* **Step 3:** Base case: if `index == len(digits)`, append `"".join(path)` to `result` and return.
* **Step 4:** Loop through each letter in `phone[digits[index]]`, append to `path`, recurse with `index + 1`, and `.pop()` afterward.

**Example:**

* **Input:** `"23"`
* **Output:** `["ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"]`

### 123. Palindromic Substrings Counter

**The Problem:**
Given a string `s`, return the **total number of palindromic substrings** in it (substrings with different start or end indices are counted separately even if they have identical characters).

**How to approach this (Prompt):**

* **Step 1:** Write a helper `count_palindromes(left, right)` that increments a local counter and expands (`left -= 1`, `right += 1`) while `left >= 0`, `right < len(s)`, and `s[left] == s[right]`.
* **Step 2:** Initialize `total = 0` and loop `i` from `0` to `len(s) - 1`.
* **Step 3:** Add `count_palindromes(i, i)` (odd centers) and `count_palindromes(i, i + 1)` (even centers) to `total`.
* **Step 4:** Return `total`.

**Example:**

* **Input:** `"aaa"`
* **Output:** `6` *(`"a"`, `"a"`, `"a"`, `"aa"`, `"aa"`, `"aaa"`)*

### 124. Unique Paths in a Grid

**The Problem:**
A robot is at the top-left corner `(0, 0)` of an `m x n` grid and can only move **down** or **right**. How many unique paths exist to reach the bottom-right corner `(m - 1, n - 1)`?

**How to approach this (Prompt):**

* **Step 1:** Create a 1D DP row `dp = [1] * n` representing the top row (since there is only `1` way to reach any cell in row `0`).
* **Step 2:** Loop `r` from `1` to `m - 1`.
* **Step 3:** Inside it, loop `c` from `1` to `n - 1` and update `dp[c] += dp[c - 1]` (paths from above + paths from left).
* **Step 4:** Return `dp[-1]`.

**Example:**

* **Input:** `m = 3`, `n = 7`
* **Output:** `28`

### 125. Partition Equal Subset Sum

**The Problem:**
Given a non-empty list of positive integers `nums`, return `True` if the array can be partitioned into **two subsets** such that the sum of elements in both subsets is equal.

**How to approach this (Prompt):**

* **Step 1:** Compute `total = sum(nums)`. If `total % 2 != 0`, return `False` immediately. Set `target = total // 2`.
* **Step 2:** Initialize a set `possible_sums = {0}`.
* **Step 3:** Loop through each `num` in `nums`, creating new sums `{s + num for s in possible_sums}` and merging them into `possible_sums`.
* **Step 4:** Return `target in possible_sums`.

**Example:**

* **Input:** `[1, 5, 11, 5]`
* **Output:** `True` *(`[1, 5, 5]` and `[11]` both sum to 11)*

### 126. Validate Binary Search Tree (BST)

**The Problem:**
Given the `root` of a binary tree, determine if it is a valid **Binary Search Tree** (every node in the left subtree is strictly less than the node, and every node in the right subtree is strictly greater).

**How to approach this (Prompt):**

* **Step 1:** Write a recursive helper `validate(node, low, high)` starting with `low = float('-inf')` and `high = float('inf')`.
* **Step 2:** If `node is None`, return `True`.
* **Step 3:** If not `(low < node.val < high)`, return `False`.
* **Step 4:** Recursively return `validate(node.left, low, node.val) and validate(node.right, node.val, high)`.

**Example:**

* **Input:** Tree `[2, 1, 3]` -> **Output:** `True`
* **Input:** Tree `[5, 1, 4, None, None, 3, 6]` -> **Output:** `False`

### 127. Lowest Common Ancestor of a Binary Tree

**The Problem:**
Given a binary tree and two nodes `p` and `q`, find their **Lowest Common Ancestor (LCA)**—the lowest node in the tree that has both `p` and `q` as descendants (a node can be a descendant of itself).

**How to approach this (Prompt):**

* **Step 1:** Base case: if `root is None` or `root == p` or `root == q`, return `root`.
* **Step 2:** Recursively search the left and right subtrees: `left = lca(root.left, p, q)` and `right = lca(root.right, p, q)`.
* **Step 3:** If both `left` and `right` are non-null, `p` and `q` lie in opposite subtrees, so `root` is the LCA—return `root`.
* **Step 4:** Otherwise, return whichever of `left` or `right` is non-null.

**Example:**

* **Input:** Tree `[3, 5, 1, 6, 2, 0, 8]`, `p = 5`, `q = 1`
* **Output:** Node `3`

### 128. Clone Graph (Deep Copy)

**The Problem:**
Given a reference of a node in a connected undirected graph (each node has `val` and `neighbors`), return a **deep copy (clone)** of the entire graph.

**How to approach this (Prompt):**

* **Step 1:** If `node is None`, return `None`. Create a dictionary `old_to_new = {}` to map original nodes to their clones.
* **Step 2:** Write a recursive `dfs(curr)` function: if `curr` is already in `old_to_new`, return `old_to_new[curr]`.
* **Step 3:** Create `copy = Node(curr.val)` and store `old_to_new[curr] = copy` *before* recursing on neighbors (to handle cycles).
* **Step 4:** Loop through `curr.neighbors`, append `dfs(neighbor)` to `copy.neighbors`, and return `copy`.

**Example:**

* **Input:** Adjacency list `[[2, 4], [1, 3], [2, 4], [1, 3]]`
* **Output:** Deep copy of the 4-node cycle graph.

### 129. Non-Overlapping Intervals (Minimum Removals)

**The Problem:**
Given a list of intervals `[start, end]`, return the **minimum number of intervals you need to remove** to make the rest of the intervals non-overlapping.

**How to approach this (Prompt):**

* **Step 1:** Sort intervals by their **end time** in ascending order: `intervals.sort(key=lambda x: x[1])`.
* **Step 2:** Track `prev_end = intervals[0][1]` and `removals = 0`.
* **Step 3:** Loop through the remaining intervals `[start, end]`.
* **Step 4:** If `start < prev_end`, there is an overlap—increment `removals += 1` (keeping the earlier-ending interval); otherwise update `prev_end = end`. Return `removals`.

**Example:**

* **Input:** `[[1, 2], [2, 3], [3, 4], [1, 3]]`
* **Output:** `1` *(Remove `[1, 3]`)*

### 130. Insert Interval

**The Problem:**
Given a list of non-overlapping intervals sorted by start time and a `newInterval`, insert `newInterval` into the list (merging if necessary) so the result remains sorted and non-overlapping.

**How to approach this (Prompt):**

* **Step 1:** Initialize `result = []` and index `i = 0`.
* **Step 2:** Append all intervals that end strictly before `newInterval` starts (`intervals[i][1] < newInterval[0]`).
* **Step 3:** While `i < len(intervals)` and `intervals[i][0] <= newInterval[1]`, merge by updating `newInterval = [min(newInterval[0], intervals[i][0]), max(newInterval[1], intervals[i][1])]` and `i += 1`. Append `newInterval` to `result`.
* **Step 4:** Extend `result` with any remaining intervals `intervals[i:]` and return `result`.

**Example:**

* **Input:** `intervals = [[1, 3], [6, 9]]`, `newInterval = [2, 5]`
* **Output:** `[[1, 5], [6, 9]]`

### 131. Sort Colors (Dutch National Flag Algorithm)

**The Problem:**
Given a list containing only `0`s, `1`s, and `2`s, sort them in-place in a **single pass** using constant extra space.

**How to approach this (Prompt):**

* **Step 1:** Set three pointers: `low = 0`, `mid = 0`, and `high = len(nums) - 1`.
* **Step 2:** Loop `while mid <= high`.
* **Step 3:** If `nums[mid] == 0`, swap `nums[low]` and `nums[mid]`, then increment both `low += 1` and `mid += 1`.
* **Step 4:** If `nums[mid] == 1`, just `mid += 1`. If `nums[mid] == 2`, swap `nums[mid]` and `nums[high]` and decrement `high -= 1` (do not increment `mid` yet because the swapped element from `high` hasn't been inspected).

**Example:**

* **Input:** `[2, 0, 2, 1, 1, 0]`
* **Output:** `[0, 0, 1, 1, 2, 2]`

### 132. Next Permutation

**The Problem:**
Rearrange a list of integers into the lexicographically next greater permutation of numbers. If no greater permutation exists (sorted descending), rearrange it into the lowest possible order (sorted ascending), in-place.

**How to approach this (Prompt):**

* **Step 1:** Scan from right to left to find the first pivot index `i` where `nums[i] < nums[i + 1]`. If none exists, reverse the entire list and return.
* **Step 2:** Scan from the right end to find the first index `j > i` where `nums[j] > nums[i]`.
* **Step 3:** Swap `nums[i]` and `nums[j]`.
* **Step 4:** Reverse the subarray to the right of `i` (`nums[i + 1:] = reversed(nums[i + 1:])`).

**Example:**

* **Input:** `[1, 2, 3]` -> **Output:** `[1, 3, 2]`
* **Input:** `[3, 2, 1]` -> **Output:** `[1, 2, 3]`

### 133. Maximum Product Subarray

**The Problem:**
Given an integer list `nums` (which can include negative numbers and zeros), find the contiguous subarray that has the **largest product** and return that product.

**How to approach this (Prompt):**

* **Step 1:** Track both `curr_max = nums[0]` and `curr_min = nums[0]` (because a negative number multiplied by a large negative product becomes a large positive product), plus `global_max = nums[0]`.
* **Step 2:** Loop through each `num` in `nums[1:]`.
* **Step 3:** Compute candidates `(num, curr_max * num, curr_min * num)`, setting `curr_max = max(candidates)` and `curr_min = min(candidates)`.
* **Step 4:** Update `global_max = max(global_max, curr_max)` and return `global_max`.

**Example:**

* **Input:** `[2, 3, -2, 4]`
* **Output:** `6` *(Subarray `[2, 3]`)*

### 134. Spiral Matrix III (Walking Outward From Start)

**The Problem:**
Starting at `(rStart, cStart)` in an `rows x cols` grid facing East, walk in a clockwise spiral outward, recording all valid grid coordinates visited until all `rows * cols` cells are covered.

**How to approach this (Prompt):**

* **Step 1:** Define clockwise direction vectors `dirs = [(0, 1), (1, 0), (0, -1), (-1, 0)]` (East, South, West, North), `step_len = 1`, `dir_idx = 0`, and `visited = []`.
* **Step 2:** Loop `while len(visited) < rows * cols`.
* **Step 3:** Notice the step length pattern increases every two turns (`1, 1, 2, 2, 3, 3, ...`): repeat twice per `step_len`, taking `step_len` single steps in `dirs[dir_idx]`, recording `(r, c)` whenever inside grid bounds, then turning `dir_idx = (dir_idx + 1) % 4`.
* **Step 4:** Increment `step_len += 1` after every pair of directions and return `visited`.

**Example:**

* **Input:** `rows = 1`, `cols = 4`, `rStart = 0`, `cStart = 0`
* **Output:** `[[0, 0], [0, 1], [0, 2], [0, 3]]`

## Part 3: Advanced Challenges (135–150)

### 135. Word Search II (Trie + Backtracking)

**The Problem:**
Given an `m x n` board of characters and a list of strings `words`, return **all words** from the list that can be constructed on the board simultaneously.

**How to approach this (Prompt):**

* **Step 1:** Insert all words from `words` into a **Trie**, storing the complete word at each terminal node (`node['#'] = word`).
* **Step 2:** Loop through every cell `(r, c)` on the board and launch `dfs(r, c, root_trie_node)` whenever `board[r][c]` is in the Trie root.
* **Step 3:** In `dfs`, advance to `next_node = node[char]`. If `'#' in next_node`, add `next_node.pop('#')` to `result` (popping prevents duplicate finds).
* **Step 4:** Temporarily mark `board[r][c] = "*"`, recurse on all 4 neighbors matching keys in `next_node`, and restore `board[r][c]` afterward.

**Example:**

* **Input:** `board = [["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]]`, `words = ["oath","pea","eat","rain"]`
* **Output:** `["eat", "oath"]`

### 136. Binary Tree Maximum Path Sum

**The Problem:**
A path in a binary tree is any sequence of connected nodes (need not pass through the root). Find the **maximum path sum** of any non-empty path in the tree.

**How to approach this (Prompt):**

* **Step 1:** Initialize a nonlocal/instance variable `max_sum = float('-inf')`.
* **Step 2:** Write `max_gain(node)`: if `node is None`, return `0`.
* **Step 3:** Recursively compute `left_gain = max(max_gain(node.left), 0)` and `right_gain = max(max_gain(node.right), 0)` (clamping negative branches to `0`).
* **Step 4:** Update `max_sum = max(max_sum, node.val + left_gain + right_gain)` (an arch path through `node`), and return `node.val + max(left_gain, right_gain)` to `node`'s parent.

**Example:**

* **Input:** Tree `[-10, 9, 20, None, None, 15, 7]`
* **Output:** `42` *(Path `15 -> 20 -> 7`)*

### 137. Reconstruct Itinerary (Eulerian Path / Hierholzer's Algorithm)

**The Problem:**
Given a list of airline tickets `[from, to]`, reconstruct the itinerary starting at `"JFK"` that uses **every ticket once**. If multiple valid itineraries exist, return the one with the smallest lexical order.

**How to approach this (Prompt):**

* **Step 1:** Build an adjacency dictionary mapping each departure airport to a **sorted** list of destinations (sorted in reverse so `.pop()` gives the lexically smallest destination in $O(1)$ time).
* **Step 2:** Write a post-order DFS function `visit(airport)` and initialize `route = []`.
* **Step 3:** While `adj[airport]` is non-empty, pop the next destination and call `visit(next_dest)`.
* **Step 4:** Append `airport` to `route` after all outgoing edges are exhausted, then return `route[::-1]`.

**Example:**

* **Input:** `[["MUC", "LHR"], ["JFK", "MUC"], ["SFO", "SJC"], ["LHR", "SFO"]]`
* **Output:** `["JFK", "MUC", "LHR", "SFO", "SJC"]`

### 138. Minimum Cost to Connect All Points (Prim's / Kruskal's MST)

**The Problem:**
Given `n` 2D points `[x, y]`, the cost to connect two points is their Manhattan distance $|x_i - x_j| + |y_i - y_j|$. Return the **minimum total cost** to connect all points into a single Minimum Spanning Tree.

**How to approach this (Prompt):**

* **Step 1:** Use **Prim's Algorithm**: start with `visited = set()`, `min_heap = [(0, 0)]` (`(cost, point_index)`), and `total_cost = 0`.
* **Step 2:** Loop `while len(visited) < n` and pop `(cost, u)` from `min_heap`.
* **Step 3:** If `u in visited`, `continue`. Otherwise, add `u` to `visited` and add `cost` to `total_cost`.
* **Step 4:** For every unvisited point `v`, push `(manhattan_dist(u, v), v)` onto `min_heap`. Return `total_cost`.

**Example:**

* **Input:** `[[0, 0], [2, 2], [3, 10], [5, 2], [7, 0]]`
* **Output:** `20`

### 139. Swim in Rising Water (Dijkstra / Min-Heap on Grid)

**The Problem:**
In an `n x n` grid where `grid[r][c]` represents elevation, rain rises so at time `t` water depth is `t`. Starting at `(0, 0)`, find the **least time `t`** until you can swim to `(n - 1, n - 1)` (moving 4-directionally across cells with elevation $\le t$).

**How to approach this (Prompt):**

* **Step 1:** Initialize `min_heap = [(grid[0][0], 0, 0)]` storing `(max_elevation_so_far, r, c)` and a `visited = {(0, 0)}` set.
* **Step 2:** Pop `(t, r, c)` using `heapq.heappop`. If `r == n - 1 and c == n - 1`, return `t`.
* **Step 3:** Explore all 4 neighbors `(nr, nc)` within grid bounds that are not in `visited`.
* **Step 4:** Add `(nr, nc)` to `visited` and push `(max(t, grid[nr][nc]), nr, nc)` onto `min_heap`.

**Example:**

* **Input:** `[[0, 2], [1, 3]]`
* **Output:** `3`

### 140. Distinct Subsequences

**The Problem:**
Given two strings `s` and `t`, return the **number of distinct subsequences** of `s` which equal `t`.

**How to approach this (Prompt):**

* **Step 1:** Create a 2D DP grid `dp` of size `(m + 1) x (n + 1)` initialized to `0`, with `dp[i][0] = 1` for all `i` (there is `1` way to form an empty string `t`).
* **Step 2:** Loop `i` from `1` to `m` and `j` from `1` to `n`.
* **Step 3:** If `s[i - 1] == t[j - 1]`, you can either match the character or skip it in `s`: `dp[i][j] = dp[i - 1][j - 1] + dp[i - 1][j]`.
* **Step 4:** Otherwise, you must skip `s[i - 1]`: `dp[i][j] = dp[i - 1][j]`. Return `dp[m][n]`.

**Example:**

* **Input:** `s = "rabbbit"`, `t = "rabbit"`
* **Output:** `3`

### 141. Wildcard Matching (`?` and `*`)

**The Problem:**
Implement wildcard pattern matching where `'?'` matches any single character and `'*'` matches **any sequence of characters** (including the empty sequence) across the entire string `s`.

**How to approach this (Prompt):**

* **Step 1:** Use a greedy two-pointer approach: `s_idx = 0`, `p_idx = 0`, `star_idx = -1`, `match_idx = 0`.
* **Step 2:** Loop `while s_idx < len(s)`. If `p_idx < len(p)` and `p[p_idx] in {s[s_idx], '?'}`, advance both `s_idx += 1` and `p_idx += 1`.
* **Step 3:** Else if `p_idx < len(p) and p[p_idx] == '*'`, record `star_idx = p_idx`, `match_idx = s_idx`, and advance `p_idx += 1`.
* **Step 4:** Else if `star_idx != -1`, backtrack to the last `'*'` (`p_idx = star_idx + 1`, `match_idx += 1`, `s_idx = match_idx`); otherwise return `False`. At the end, verify any remaining pattern characters are all `'*'`.

**Example:**

* **Input:** `s = "adceb"`, `p = "*a*b"`
* **Output:** `True`

### 142. Basic Calculator (With `+`, `-`, and Nested Parentheses)

**The Problem:**
Given a valid string expression `s` containing integers, `'+'`, `'-'`, `'('`, `')'`, and spaces, evaluate and return its integer result without using `eval()`.

**How to approach this (Prompt):**

* **Step 1:** Track `result = 0`, `num = 0`, `sign = 1`, and an empty `stack = []`.
* **Step 2:** Loop through each character `ch` in `s`: if `ch.isdigit()`, build `num = num * 10 + int(ch)`.
* **Step 3:** On `'+'` or `'-'`, add `sign * num` to `result`, reset `num = 0`, and set `sign = 1` or `-1`.
* **Step 4:** On `'('`, push `(result, sign)` onto `stack` and reset `result = 0, sign = 1`. On `')'`, add `sign * num` to `result`, pop `(prev_res, prev_sign)`, and set `result = prev_res + prev_sign * result`.

**Example:**

* **Input:** `"(1+(4+5+2)-3)+(6+8)"`
* **Output:** `23`

### 143. Bus Routes (Minimum Buses to Target Stop)

**The Problem:**
Given `routes` where `routes[i]` is a circular bus route of stops, and integers `source` and `target`, return the **least number of buses** you must take to travel from `source` to `target` (or `-1` if impossible).

**How to approach this (Prompt):**

* **Step 1:** If `source == target`, return `0`. Map every bus stop to the list of bus route indices visiting it: `stop_to_routes = defaultdict(list)`.
* **Step 2:** Initialize a BFS `deque([(source, 0)])` (`(current_stop, buses_taken)`), `visited_stops = {source}`, and `visited_routes = set()`.
* **Step 3:** Pop `(stop, buses)`. For each `route_idx` in `stop_to_routes[stop]`, skip if `route_idx in visited_routes`; otherwise add it to `visited_routes`.
* **Step 4:** Loop through every `next_stop` in `routes[route_idx]`: if `next_stop == target`, return `buses + 1`. Otherwise enqueue `(next_stop, buses + 1)` if unvisited.

**Example:**

* **Input:** `routes = [[1, 2, 7], [3, 6, 7]]`, `source = 1`, `target = 6`
* **Output:** `2`

### 144. Split Array Largest Sum (Minimize Maximum Subarray Sum)

**The Problem:**
Given a non-negative integer list `nums` and an integer `k`, split `nums` into `k` non-empty continuous subarrays such that the **largest sum among these `k` subarrays is minimized**.

**How to approach this (Prompt):**

* **Step 1:** Binary search on the answer: `low = max(nums)` and `high = sum(nums)`.
* **Step 2:** Write a greedy helper `can_split(max_allowed)` that counts how many subarrays are needed if no subarray exceeds `max_allowed`, returning `subarrays <= k`.
* **Step 3:** While `low < high`, test `mid = (low + high) // 2`.
* **Step 4:** If `can_split(mid)` is `True`, tighten `high = mid`; otherwise set `low = mid + 1`. Return `low`.

**Example:**

* **Input:** `nums = [7, 2, 5, 10, 8]`, `k = 2`
* **Output:** `18` *(Split into `[7, 2, 5]` and `[10, 8]`)*

### 145. First Missing Positive ($O(n)$ Time, $O(1)$ Space)

**The Problem:**
Given an unsorted integer list `nums`, find the **smallest missing positive integer** in $O(n)$ time and $O(1)$ auxiliary space.

**How to approach this (Prompt):**

* **Step 1:** Use **cyclic sort**: place every positive integer `x` in range `1 <= x <= n` into its "home" index `x - 1`.
* **Step 2:** Loop `i` from `0` to `n - 1`: `while 1 <= nums[i] <= n and nums[nums[i] - 1] != nums[i]`, swap `nums[i]` with `nums[nums[i] - 1]`.
* **Step 3:** Do a second pass `i` from `0` to `n - 1`: the first index where `nums[i] != i + 1` gives the answer `i + 1`.
* **Step 4:** If all positions `1..n` are occupied, return `n + 1`.

**Example:**

* **Input:** `[3, 4, -1, 1]`
* **Output:** `2`

### 146. Critical Connections in a Network (Tarjan's Bridge-Finding Algorithm)

**The Problem:**
Given `n` servers and undirected `connections`, find all **critical connections (bridges)**—edges whose removal disconnects the network.

**How to approach this (Prompt):**

* **Step 1:** Build an adjacency list `graph`, and initialize arrays `disc = [-1] * n` (discovery time), `low = [-1] * n` (lowest reachable ancestor), `time = 0`, and `bridges = []`.
* **Step 2:** Write `dfs(u, parent)`: set `disc[u] = low[u] = time`, increment `time += 1`.
* **Step 3:** For each neighbor `v` of `u`: skip `v == parent`. If `disc[v] == -1`, recurse `dfs(v, u)` and update `low[u] = min(low[u], low[v])`. If `low[v] > disc[u]`, append `[u, v]` to `bridges`.
* **Step 4:** If `v` was already visited, update `low[u] = min(low[u], disc[v])`. Return `bridges`.

**Example:**

* **Input:** `n = 4`, `connections = [[0, 1], [1, 2], [2, 0], [1, 3]]`
* **Output:** `[[1, 3]]`

### 147. Russian Doll Envelopes (2D Longest Increasing Subsequence)

**The Problem:**
Given envelopes `[width, height]`, one envelope can fit inside another if and only if **both** its width and height are strictly greater. Find the maximum number of envelopes you can Russian-doll (nest) in $O(n \log n)$ time.

**How to approach this (Prompt):**

* **Step 1:** Sort envelopes by width **ascending**, and for equal widths sort height **descending**: `envelopes.sort(key=lambda x: (x[0], -x[1]))` (descending height prevents nesting two envelopes of identical width).
* **Step 2:** Extract the sequence of heights `[h for _, h in envelopes]`.
* **Step 3:** Compute the Longest Increasing Subsequence on those heights using `bisect.bisect_left` on a `tails` array.
* **Step 4:** Return `len(tails)`.

**Example:**

* **Input:** `[[5, 4], [6, 4], [6, 7], [2, 3]]`
* **Output:** `3` *(`[2, 3] -> [5, 4] -> [6, 7]`)*

### 148. LFU Cache (Least Frequently Used)

**The Problem:**
Design an `LFUCache` class supporting `get(key)` and `put(key, value)` in $O(1)$ average time. When full, evict the key with the **lowest access frequency** (breaking ties by evicting the least recently used key).

**How to approach this (Prompt):**

* **Step 1:** Maintain `key_to_val_freq = {}` mapping `key -> (val, freq)`, `freq_to_keys = defaultdict(OrderedDict)` mapping `freq -> OrderedDict of keys`, and `min_freq = 0`.
* **Step 2:** Write a helper `_touch(key)` that moves `key` from `freq_to_keys[freq]` to `freq_to_keys[freq + 1]`, updates its stored frequency, and increments `min_freq` if `freq_to_keys[min_freq]` becomes empty.
* **Step 3:** In `get(key)`, return `-1` if missing; otherwise call `_touch(key)` and return `val`.
* **Step 4:** In `put(key, value)`, if `key` exists, update `val` and `_touch(key)`. Otherwise, if at capacity, evict the oldest key from `freq_to_keys[min_freq]` using `.popitem(last=False)`, insert the new key at `freq = 1`, and reset `min_freq = 1`.

**Example:**

* **Input:** Capacity `2` -> `put(1, 1)`, `put(2, 2)`, `get(1)` -> `1`, `put(3, 3)` (evicts key 2), `get(2)` -> `-1`

### 149. Max Points on a Straight Line

**The Problem:**
Given an array of 2D coordinates `points = [[x, y], ...]`, return the **maximum number of points** that lie on the exact same straight line.

**How to approach this (Prompt):**

* **Step 1:** If `len(points) <= 2`, return `len(points)`. Initialize `max_points = 1`.
* **Step 2:** Fix an anchor point `i` from `0` to `n - 1` and create a slope frequency map `slopes = defaultdict(int)`.
* **Step 3:** For every `j > i`, compute `dx = x2 - x1` and `dy = y2 - y1`. Reduce `(dx, dy)` by `g = math.gcd(dx, dy)` and normalize the sign (so `(1, -2)` and `(-1, 2)` share the same tuple) to avoid floating-point precision bugs.
* **Step 4:** Increment `slopes[slope] += 1` and update `max_points = max(max_points, slopes[slope] + 1)`.

**Example:**

* **Input:** `[[1, 1], [3, 2], [5, 3], [4, 1], [2, 3], [1, 4]]`
* **Output:** `4`

### 150. Trapping Rain Water II (3D Elevation Map)

**The Problem:**
Given an `m x n` integer matrix `heightMap` representing the height of each unit cell in a 3D elevation map, return the total **volume of water** it can trap after raining.

**How to approach this (Prompt):**

* **Step 1:** Water leaks out through the lowest boundary wall—initialize a `min_heap = []` and push all outer border cells `(heightMap[r][c], r, c)`, marking them in a `visited` set.
* **Step 2:** Track `water = 0` and pop the lowest boundary cell `(height, r, c)` using `heapq.heappop(min_heap)`.
* **Step 3:** Check all 4 unvisited neighbors `(nr, nc)`: mark `(nr, nc)` visited, and if `heightMap[nr][nc] < height`, add `height - heightMap[nr][nc]` to `water`.
* **Step 4:** Push `(max(height, heightMap[nr][nc]), nr, nc)` onto `min_heap` (raising the effective water barrier) and repeat until the heap is empty.

**Example:**

* **Input:** `[[1, 4, 3, 1, 3, 2], [3, 2, 1, 3, 2, 4], [2, 3, 3, 2, 3, 1]]`
* **Output:** `4`