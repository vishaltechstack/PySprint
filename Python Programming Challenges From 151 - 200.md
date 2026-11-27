# 50 More Python Programming Challenges (151–200: Basic to Advanced)

A fourth curated collection of 50 unique Python programming challenges progressing from foundational syntax to advanced algorithms and data structures. Each challenge includes a clear problem statement, an easy-to-understand step-by-step prompt, and an example—without giving away the code solution.

## Part 1: Basic Challenges (151–167)

### 151. Prime Factorization of a Number

**The Problem:**
Write a program that takes a positive integer `n > 1` and returns a list of its **prime factors** in ascending order (including repeated factors).

**How to approach this (Prompt):**

* **Step 1:** Initialize an empty list `factors = []` and set `divisor = 2`.

* **Step 2:** Run a `while divisor * divisor <= n` loop.

* **Step 3:** Inside it, use a `while n % divisor == 0` loop: append `divisor` to `factors` and divide `n //= divisor`. After the inner loop, increment `divisor += 1`.

* **Step 4:** If `n > 1` after the outer loop finishes, append the remaining prime `n` to `factors` and print `factors`.

**Example:**

* **Input:** `84`

* **Output:** `[2, 2, 3, 7]` *(Explanation:* $2 \times 2 \times 3 \times 7 = 84$*)*

### 152. Secret Santa / Derangement Shuffle Checker

**The Problem:**
Given two lists of names `givers` and `receivers` of equal length, verify whether the assignment is a valid **derangement**—meaning every giver is paired with a unique receiver, and **nobody is assigned to themselves**.

**How to approach this (Prompt):**

* **Step 1:** Check if `set(givers) != set(receivers)` or `len(givers) != len(set(receivers))` (ensuring everyone receives exactly once). If so, print `False`.

* **Step 2:** Loop through pairs `(g, r)` using `zip(givers, receivers)`.

* **Step 3:** If any pair has `g == r`, print `False` immediately.

* **Step 4:** If the loop finishes without any self-matches, print `True`.

**Example:**

* **Input:** `givers = ["Alice", "Bob", "Charlie"]`, `receivers = ["Bob", "Charlie", "Alice"]`

* **Output:** `True`

### 153. Matrix Toeplitz Checker

**The Problem:**
Given an `m x n` 2D list of integers, return `True` if the matrix is **Toeplitz**—meaning every diagonal from top-left to bottom-right has the exact same elements.

**How to approach this (Prompt):**

* **Step 1:** Loop row index `r` from `1` to `len(matrix) - 1`.

* **Step 2:** Inside it, loop column index `c` from `1` to `len(matrix[0]) - 1`.

* **Step 3:** Compare each cell `matrix[r][c]` with its upper-left diagonal neighbor `matrix[r - 1][c - 1]`.

* **Step 4:** If any pair differs, return `False`; otherwise return `True` after checking all cells.

**Example:**

* **Input:** `[[1, 2, 3, 4], [5, 1, 2, 3], [9, 5, 1, 2]]`

* **Output:** `True`

### 154. Consecutive Characters Power

**The Problem:**
Given a string `s`, return the **maximum length** of a non-empty substring that contains only **one unique character** repeated consecutively.

**How to approach this (Prompt):**

* **Step 1:** If `s` is empty, return `0`. Initialize `max_power = 1` and `current_streak = 1`.

* **Step 2:** Loop `i` from `1` to `len(s) - 1`.

* **Step 3:** If `s[i] == s[i - 1]`, increment `current_streak += 1` and update `max_power = max(max_power, current_streak)`.

* **Step 4:** Otherwise, reset `current_streak = 1`. Print `max_power`.

**Example:**

* **Input:** `"abbcccddddeeeeedcba"`

* **Output:** `5` *(The substring `"eeeee"` has length 5)*

### 155. Happy Number Checker

**The Problem:**
A **happy number** is defined by starting with any positive integer, replacing the number by the sum of the squares of its digits, and repeating the process until the number equals `1` (happy) or loops endlessly in a cycle (unhappy). Return `True` if `n` is happy.

**How to approach this (Prompt):**

* **Step 1:** Create an empty `seen = set()` to detect infinite cycles.

* **Step 2:** Run a `while n != 1 and n not in seen` loop.

* **Step 3:** Add `n` to `seen`, then replace `n` with `sum(int(digit) ** 2 for digit in str(n))`.

* **Step 4:** When the loop ends, return `n == 1`.

**Example:**

* **Input:** `19`

* **Output:** `True` *(Explanation:* $1^2+9^2=82 \rightarrow 8^2+2^2=68 \rightarrow 6^2+8^2=100 \rightarrow 1^2+0^2+0^2=1$*)*

### 156. Reverse Bits of an 8-Bit Unsigned Integer

**The Problem:**
Given an integer `n` between `0` and `255` (8-bit unsigned integer), reverse its 8 binary bits and print the resulting decimal integer.

**How to approach this (Prompt):**

* **Step 1:** Initialize `reversed_num = 0`.

* **Step 2:** Loop `8` times (`for _ in range(8):`).

* **Step 3:** Shift `reversed_num` left by 1 bit and OR it with the lowest bit of `n`: `reversed_num = (reversed_num << 1) | (n & 1)`.

* **Step 4:** Right-shift `n >>= 1` to process the next bit, then print `reversed_num`.

**Example:**

* **Input:** `43` *(8-bit binary: `00101011`)*

* **Output:** `212` *(Reversed binary: `11010100`)*

### 157. Count Odd Numbers in an Interval Range ($O(1)$ Math)

**The Problem:**
Given two non-negative integers `low` and `high`, return the **count of odd numbers** between `low` and `high` (inclusive) without looping.

**How to approach this (Prompt):**

* **Step 1:** Notice that roughly half of all integers in any range are odd.

* **Step 2:** Count how many odd numbers exist from `1` up to `high` using `(high + 1) // 2`.

* **Step 3:** Count how many odd numbers exist strictly before `low` (from `1` to `low - 1`) using `low // 2`.

* **Step 4:** Subtract the two counts: `(high + 1) // 2 - (low // 2)`.

**Example:**

* **Input:** `low = 3`, `high = 7`

* **Output:** `3` *(The odd numbers are `3, 5, 7`)*

### 158. Find the Town Judge

**The Problem:**
In a town of `n` people labeled `1` to `n`, the town judge trusts **nobody**, and **everybody else** trusts the town judge. Given `n` and a list of `[a, b]` pairs (`a` trusts `b`), return the label of the town judge or `-1` if none exists.

**How to approach this (Prompt):**

* **Step 1:** Create a `trust_score = [0] * (n + 1)` list tracking net trust (`in_degree - out_degree`).

* **Step 2:** For each `[a, b]` in `trust`, decrement `trust_score[a] -= 1` (because `a` trusts someone) and increment `trust_score[b] += 1` (because `b` is trusted).

* **Step 3:** Loop `person` from `1` to `n`.

* **Step 4:** Return the `person` whose `trust_score[person] == n - 1`, or `-1` if none matches.

**Example:**

* **Input:** `n = 3`, `trust = [[1, 3], [2, 3]]`

* **Output:** `3`

### 159. Monotonic Array Checker

**The Problem:**
An array is **monotonic** if it is either entirely non-increasing or entirely non-decreasing. Given a list of integers `nums`, return `True` if it is monotonic.

**How to approach this (Prompt):**

* **Step 1:** Initialize two boolean flags: `increasing = True` and `decreasing = True`.

* **Step 2:** Loop `i` from `1` to `len(nums) - 1`.

* **Step 3:** If `nums[i] > nums[i - 1]`, set `decreasing = False`. If `nums[i] < nums[i - 1]`, set `increasing = False`.

* **Step 4:** Return `increasing or decreasing`.

**Example:**

* **Input:** `[6, 5, 4, 4]` -> **Output:** `True`

* **Input:** `[1, 3, 2]` -> **Output:** `False`

### 160. Ransom Note Constructor

**The Problem:**
Given two strings `ransomNote` and `magazine`, return `True` if `ransomNote` can be constructed by using the letters from `magazine` (each letter in `magazine` can only be used once).

**How to approach this (Prompt):**

* **Step 1:** Count the available frequency of every letter in `magazine` using a dictionary or `collections.Counter`.

* **Step 2:** Loop through each character `ch` in `ransomNote`.

* **Step 3:** Check if `mag_counts.get(ch, 0) == 0`—if so, return `False` immediately.

* **Step 4:** Decrement `mag_counts[ch] -= 1` and return `True` after the loop completes.

**Example:**

* **Input:** `ransomNote = "aa"`, `magazine = "aab"`

* **Output:** `True`

### 161. Add Binary Strings Without `int(x, 2)`

**The Problem:**
Given two binary strings `a` and `b`, return their sum as a binary string without converting them using `int(..., 2)` or `bin()`.

**How to approach this (Prompt):**

* **Step 1:** Set pointers `i = len(a) - 1`, `j = len(b) - 1`, `carry = 0`, and `result = []`.

* **Step 2:** Loop `while i >= 0 or j >= 0 or carry`.

* **Step 3:** Add `carry`, `int(a[i])` (if `i >= 0`), and `int(b[j])` (if `j >= 0`) into `total`. Append `str(total % 2)` to `result` and update `carry = total // 2`.

* **Step 4:** Decrement `i -= 1` and `j -= 1`. Reverse `result` and join with `"".join(...)`.

**Example:**

* **Input:** `a = "1010"`, `b = "1011"`

* **Output:** `"10101"`

### 162. Pivot Index (Equilibrium Index)

**The Problem:**
Given a list of integers `nums`, find the leftmost **pivot index** where the sum of all numbers strictly to the left equals the sum of all numbers strictly to the right. Return `-1` if none exists.

**How to approach this (Prompt):**

* **Step 1:** Calculate `total_sum = sum(nums)` and initialize `left_sum = 0`.

* **Step 2:** Loop through `i, num` using `enumerate(nums)`.

* **Step 3:** Compute `right_sum = total_sum - left_sum - num`. If `left_sum == right_sum`, return `i`.

* **Step 4:** Add `num` to `left_sum` and continue. Return `-1` if no index matches.

**Example:**

* **Input:** `[1, 7, 3, 6, 5, 6]`

* **Output:** `3` *(Left sum:* $1+7+3=11$*, Right sum:* $5+6=11$*)*

### 163. Backspace String Compare

**The Problem:**
Given two strings `s` and `t` where `'#'` represents a backspace character, return `True` if both strings become equal after typing them into an empty text editor.

**How to approach this (Prompt):**

* **Step 1:** Write a helper function `build(text)` with an empty `stack = []`.

* **Step 2:** Loop through each character `ch` in `text`: if `ch != '#'`, push it onto `stack`.

* **Step 3:** If `ch == '#'` and `stack` is non-empty, pop the top character (`stack.pop()`).

* **Step 4:** Return `build(s) == build(t)`.

**Example:**

* **Input:** `s = "ab#c"`, `t = "ad#c"`

* **Output:** `True` *(Both evaluate to `"ac"`)*

### 164. Island Perimeter

**The Problem:**
Given a `row x col` grid where `1` represents land and `0` represents water (containing one connected island with no lakes), determine the **perimeter** of the island.

**How to approach this (Prompt):**

* **Step 1:** Initialize `perimeter = 0`.

* **Step 2:** Loop through every cell `(r, c)` in the grid.

* **Step 3:** Whenever `grid[r][c] == 1`, add `4` to `perimeter`, then subtract `2` if the upper cell `(r - 1, c)` is also `1`, and subtract `2` if the left cell `(r, c - 1)` is also `1` (removing shared edges).

* **Step 4:** Print `perimeter` after checking all cells.

**Example:**

* **Input:** `[[0, 1, 0, 0], [1, 1, 1, 0], [0, 1, 0, 0], [1, 1, 0, 0]]`

* **Output:** `16`

### 165. Buddy Strings (One Swap Equality)

**The Problem:**
Given two strings `s` and `goal`, return `True` if you can swap **exactly two letters** at distinct indices in `s` so the result equals `goal`.

**How to approach this (Prompt):**

* **Step 1:** If `len(s) != len(goal)`, return `False`.

* **Step 2:** If `s == goal`, return `True` only if `s` has at least one duplicate character (`len(set(s)) < len(s)`) that can be swapped with itself.

* **Step 3:** Otherwise, collect all index pairs `diffs = [(a, b) for a, b in zip(s, goal) if a != b]`.

* **Step 4:** Return `len(diffs) == 2 and diffs[0] == diffs[1][::-1]`.

**Example:**

* **Input:** `s = "ab"`, `goal = "ba"` -> **Output:** `True`

* **Input:** `s = "ab"`, `goal = "ab"` -> **Output:** `False`

### 166. Merge Two Sorted Lists Without `.sort()`

**The Problem:**
Given two already-sorted lists `list1` and `list2`, merge them into a single sorted list in $O(m + n)$ time without calling `.sort()` or `sorted()`.

**How to approach this (Prompt):**

* **Step 1:** Initialize `i = 0`, `j = 0`, and `merged = []`.

* **Step 2:** Loop `while i < len(list1) and j < len(list2)`.

* **Step 3:** Append the smaller of `list1[i]` and `list2[j]` to `merged` and advance that pointer (`i += 1` or `j += 1`).

* **Step 4:** Extend `merged` with any remaining elements (`list1[i:]` and `list2[j:]`) and return `merged`.

**Example:**

* **Input:** `list1 = [1, 3, 5]`, `list2 = [2, 4, 6]`

* **Output:** `[1, 2, 3, 4, 5, 6]`

### 167. Reshape the Matrix

**The Problem:**
Given an `m x n` matrix and two integers `r` and `c` representing desired dimensions, return the reshaped `r x c` matrix filled in row-traversing order, or return the original matrix if reshaping is impossible.

**How to approach this (Prompt):**

* **Step 1:** Check if `len(mat) * len(mat[0]) != r * c`—if unequal, return `mat` unchanged.

* **Step 2:** Flatten all elements into a single list or iterator: `flat = [val for row in mat for val in row]`.

* **Step 3:** Slice `flat` into `r` rows of length `c` using `[flat[i * c : (i + 1) * c] for i in range(r)]`.

* **Step 4:** Return the new reshaped matrix.

**Example:**

* **Input:** `mat = [[1, 2], [3, 4]]`, `r = 1`, `c = 4`

* **Output:** `[[1, 2, 3, 4]]`

## Part 2: Intermediate Challenges (168–184)

### 168. Word Pattern Bijection

**The Problem:**
Given a `pattern` string (e.g., `"abba"`) and a space-separated string `s` (e.g., `"dog cat cat dog"`), return `True` if `s` follows the exact same one-to-one bijection pattern.

**How to approach this (Prompt):**

* **Step 1:** Split `s` into `words = s.split()`. If `len(pattern) != len(words)`, return `False`.

* **Step 2:** Create two dictionaries `char_to_word = {}` and `word_to_char = {}`.

* **Step 3:** Loop through `(ch, word)` in `zip(pattern, words)`.

* **Step 4:** If `ch` is mapped to a different word or `word` is mapped to a different char, return `False`; otherwise record both mappings and return `True` at the end.

**Example:**

* **Input:** `pattern = "abba"`, `s = "dog cat cat fish"`

* **Output:** `False`

### 169. Partition Labels

**The Problem:**
Given a string `s`, partition it into **as many parts as possible** so that each letter appears in at most one part, and return a list of integers representing the size of each part.

**How to approach this (Prompt):**

* **Step 1:** Record the **last index** of every character in `s`: `last_index = {ch: i for i, ch in enumerate(s)}`.

* **Step 2:** Initialize `partitions = []`, `start = 0`, and `end = 0`.

* **Step 3:** Loop `i, ch` in `enumerate(s)` and extend the current partition's right boundary: `end = max(end, last_index[ch])`.

* **Step 4:** When `i == end`, all characters inside `[start, end]` are self-contained—append `end - start + 1` to `partitions` and set `start = i + 1`.

**Example:**

* **Input:** `"ababcbacadefegdehijhklij"`

* **Output:** `[9, 7, 8]` *(`"ababcbaca"`, `"defegde"`, `"hijhklij"`)*

### 170. Boats to Save People

**The Problem:**
You are given a list `people` representing weights and a boat `limit`. Each boat carries **at most 2 people** at the same time provided their combined weight is $\le$ `limit`. Return the minimum number of boats needed.

**How to approach this (Prompt):**

* **Step 1:** Sort `people` in ascending order and set pointers `light = 0` and `heavy = len(people) - 1`, plus `boats = 0`.

* **Step 2:** Loop `while light <= heavy`.

* **Step 3:** Always board the heaviest remaining person (`heavy -= 1`, `boats += 1`). If the lightest person can also fit (`people[light] + people[heavy + 1] <= limit`), board them too (`light += 1`).

* **Step 4:** Return `boats`.

**Example:**

* **Input:** `people = [3, 2, 2, 1]`, `limit = 3`

* **Output:** `3` *(Boats: `(1, 2)`, `(2)`, `(3)`)*

### 171. Maximum Number of Vowels in a Substring of Given Length

**The Problem:**
Given a string `s` and an integer `k`, return the **maximum number of vowel letters** in any contiguous substring of `s` with length `k`.

**How to approach this (Prompt):**

* **Step 1:** Define `vowels = set("aeiou")`. Count vowels in the initial window `s[:k]` into `curr_vowels` and set `max_vowels = curr_vowels`.

* **Step 2:** Slide the window from `i = k` to `len(s) - 1`.

* **Step 3:** Add `1` to `curr_vowels` if `s[i] in vowels`, and subtract `1` if the outgoing character `s[i - k] in vowels`.

* **Step 4:** Update `max_vowels = max(max_vowels, curr_vowels)` and return `max_vowels`.

**Example:**

* **Input:** `s = "abciiidef"`, `k = 3`

* **Output:** `3` *(Substring `"iii"`)*

### 172. Find All Disappeared Numbers in an Array ($O(1)$ Extra Space)

**The Problem:**
Given a list `nums` of `n` integers where `1 <= nums[i] <= n`, return a list of all integers in `[1, n]` that do **not** appear in `nums` without using extra space (excluding the output list).

**How to approach this (Prompt):**

* **Step 1:** Use index sign-marking: loop through each `num` in `nums` and compute `idx = abs(num) - 1`.

* **Step 2:** Mark `nums[idx]` as seen by negating it: `nums[idx] = -abs(nums[idx])`.

* **Step 3:** Do a second pass `i` from `0` to `len(nums) - 1`: any index where `nums[i] > 0` means `i + 1` was never visited.

* **Step 4:** Return `[i + 1 for i in range(len(nums)) if nums[i] > 0]`.

**Example:**

* **Input:** `[4, 3, 2, 7, 8, 2, 3, 1]`

* **Output:** `[5, 6]`

### 173. Valid Sudoku Board Checker

**The Problem:**
Determine if a partially filled `9 x 9` Sudoku board is valid (each row, column, and `3 x 3` sub-box contains digits `'1'`–`'9'` without repetition).

**How to approach this (Prompt):**

* **Step 1:** Create three lists of 9 empty sets: `rows`, `cols`, and `boxes`.

* **Step 2:** Loop `r` from `0` to `8` and `c` from `0` to `8`. Skip cells containing `'.'`.

* **Step 3:** Compute `box_idx = (r // 3) * 3 + (c // 3)` and check if `val = board[r][c]` is already in `rows[r]`, `cols[c]`, or `boxes[box_idx]`. If so, return `False`.

* **Step 4:** Add `val` to all three sets and return `True` after checking the entire board.

**Example:**

* **Input:** Valid `9 x 9` board with no duplicate digits in rows/cols/boxes -> **Output:** `True`

### 174. Contiguous Array (Equal 0s and 1s)

**The Problem:**
Given a binary list `nums` containing only `0`s and `1`s, return the **maximum length** of a contiguous subarray with an equal number of `0` and `1`.

**How to approach this (Prompt):**

* **Step 1:** Treat `0` as `-1` and `1` as `+1`. Finding an equal number of `0`s and `1`s now becomes finding the longest subarray summing to `0`.

* **Step 2:** Initialize `first_seen = {0: -1}`, `balance = 0`, and `max_len = 0`.

* **Step 3:** Loop `i, num` in `enumerate(nums)`: add `1` if `num == 1` else `-1` to `balance`.

* **Step 4:** If `balance` is already in `first_seen`, update `max_len = max(max_len, i - first_seen[balance])`; otherwise record `first_seen[balance] = i`.

**Example:**

* **Input:** `[0, 1, 0, 0, 1, 1, 0]`

* **Output:** `6`

### 175. K Closest Points to Origin

**The Problem:**
Given a list of 2D `points = [[x, y], ...]` and an integer `k`, return the `k` closest points to the origin `(0, 0)` using Euclidean distance.

**How to approach this (Prompt):**

* **Step 1:** Notice that comparing squared distances $x^2 + y^2$ avoids unnecessary square-root calculations.

* **Step 2:** Use a max-heap of size `k` (`heap = []`) storing `(-(x*x + y*y), [x, y])` tuples.

* **Step 3:** For each point, push onto `heap`, and if `len(heap) > k`, call `heapq.heappop(heap)` to evict the farthest point.

* **Step 4:** Extract and return `[pt for _, pt in heap]`.

**Example:**

* **Input:** `points = [[3, 3], [5, -1], [-2, 4]]`, `k = 2`

* **Output:** `[[3, 3], [-2, 4]]`

### 176. Game of Life (In-Place State Transition)

**The Problem:**
Given an `m x n` grid of live (`1`) and dead (`0`) cells, compute the next generation **simultaneously in-place**: live cells with `<2` or `>3` live neighbors die; dead cells with `==3` live neighbors become alive.

**How to approach this (Prompt):**

* **Step 1:** Use intermediate state codes so simultaneous updates don't overwrite neighbor counts: `2` = was live (`1`), now dead (`0`); `3` = was dead (`0`), now live (`1`).

* **Step 2:** For each `(r, c)`, count live neighbors among all 8 directions where `grid[nr][nc] in {1, 2}`.

* **Step 3:** Apply the rules: if `grid[r][c] == 1` and `(live < 2 or live > 3)`, set `grid[r][c] = 2`. If `grid[r][c] == 0` and `live == 3`, set `grid[r][c] = 3`.

* **Step 4:** Do a final pass converting `2 -> 0` and `3 -> 1` (`grid[r][c] %= 2`).

**Example:**

* **Input:** `[[0, 1, 0], [0, 0, 1], [1, 1, 1], [0, 0, 0]]`

* **Output:** `[[0, 0, 0], [1, 0, 1], [0, 1, 1], [0, 1, 0]]`

### 177. Shortest Bridge Between Two Islands

**The Problem:**
In an `n x n` binary grid containing **exactly two islands** of `1`s, return the smallest number of `0`s you must flip to connect the two islands into one.

**How to approach this (Prompt):**

* **Step 1:** Find any `'1'` cell of the first island and run DFS to mark all cells of Island 1 as `2` while pushing all its coordinates into a BFS `deque`.

* **Step 2:** Run multi-source BFS outward layer by layer from Island 1 (`steps = 0`).

* **Step 3:** For each cell popped in the current BFS layer, inspect its 4 neighbors: if a neighbor is `1`, you've reached Island 2—return `steps` immediately.

* **Step 4:** If a neighbor is `0`, mark it `2` (visited) and push it to the queue, incrementing `steps += 1` after each layer.

**Example:**

* **Input:** `[[0, 1, 0], [0, 0, 0], [0, 0, 1]]`

* **Output:** `2`

### 178. Longest Mountain in Array

**The Problem:**
Given an integer list `arr`, return the length of the longest contiguous subarray that forms a **mountain** (strictly increases to a peak, then strictly decreases, length $\ge 3$), or `0` if none exists.

**How to approach this (Prompt):**

* **Step 1:** Initialize `max_len = 0` and loop peak candidate index `i` from `1` to `len(arr) - 2`.

* **Step 2:** Check if `arr[i - 1] < arr[i] > arr[i + 1]` (a local peak).

* **Step 3:** Expand `left = i - 1` backward while `left > 0 and arr[left - 1] < arr[left]`, and expand `right = i + 1` forward while `right < len(arr) - 1 and arr[right] > arr[right + 1]`.

* **Step 4:** Update `max_len = max(max_len, right - left + 1)` and jump `i = right` to skip redundant checks.

**Example:**

* **Input:** `[2, 1, 4, 7, 3, 2, 5]`

* **Output:** `5` *(Subarray `[1, 4, 7, 3, 2]`)*

### 179. Open the Lock (4-Wheel Combination BFS)

**The Problem:**
You have a 4-wheel lock starting at `"0000"`, a list of `deadends` that freeze the lock, and a `target` code. Each move turns one wheel one slot (`+1` or `-1`, wrapping `'0'`–`'9'`). Return the minimum turns to reach `target`, or `-1`.

**How to approach this (Prompt):**

* **Step 1:** Put `deadends` into a `visited` set. If `"0000" in visited`, return `-1`.

* **Step 2:** Initialize a BFS `deque([("0000", 0)])` and add `"0000"` to `visited`.

* **Step 3:** Pop `(code, turns)`: if `code == target`, return `turns`.

* **Step 4:** Generate all 8 neighbor codes by shifting each of the 4 digits by `+1` and `-1` modulo `10`; enqueue any neighbor not in `visited` and mark it visited.

**Example:**

* **Input:** `deadends = ["8888"]`, `target = "0009"`

* **Output:** `1`

### 180. Target Sum (`+` / `-` Expression Ways)

**The Problem:**
Given a list of integers `nums` and a `target`, count how many different expressions you can build by assigning either `'+'` or `'-'` before each integer so they evaluate to `target`.

**How to approach this (Prompt):**

* **Step 1:** Use a frequency dictionary `dp = {0: 1}` mapping reachable sums to the number of ways to form them.

* **Step 2:** Loop through each `num` in `nums` and create `next_dp = defaultdict(int)`.

* **Step 3:** For each `(curr_sum, count)` in `dp.items()`, add `count` to both `next_dp[curr_sum + num]` and `next_dp[curr_sum - num]`.

* **Step 4:** Set `dp = next_dp` and return `dp[target]` after processing all numbers.

**Example:**

* **Input:** `nums = [1, 1, 1, 1, 1]`, `target = 3`

* **Output:** `5`

### 181. Remove K Digits to Make Smallest Number

**The Problem:**
Given a non-negative integer string `num` and an integer `k`, remove `k` digits from `num` so that the remaining digits form the **smallest possible integer** (without leading zeros).

**How to approach this (Prompt):**

* **Step 1:** Initialize a monotonically increasing `stack = []`.

* **Step 2:** Loop through each `digit` in `num`: `while k > 0 and stack and stack[-1] > digit`, pop from `stack` and decrement `k -= 1`.

* **Step 3:** Push `digit` onto `stack`. If `k > 0` after the loop, slice off the remaining `k` largest digits from the end (`stack = stack[:-k]`).

* **Step 4:** Join `stack`, strip leading zeros with `.lstrip('0')`, and return the string (or `"0"` if empty).

**Example:**

* **Input:** `num = "1432219"`, `k = 3`

* **Output:** `"1219"`

### 182. Number of Enclaves (Land Cells Not Touching Boundary)

**The Problem:**
Given an `m x n` binary grid (`0` = sea, `1` = land), return the number of land cells from which you **cannot** walk off the boundary of the grid in any number of 4-directional moves.

**How to approach this (Prompt):**

* **Step 1:** Run DFS/BFS starting from every land cell (`1`) located on the four outer borders of the grid, flooding connected land cells to `0`.

* **Step 2:** Write `flood(r, c)`: if out of bounds or `grid[r][c] == 0`, return; otherwise set `grid[r][c] = 0` and recurse on all 4 neighbors.

* **Step 3:** After all border-connected landmasses are sunk, count the remaining `1`s in the interior of the grid.

* **Step 4:** Return `sum(sum(row) for row in grid)`.

**Example:**

* **Input:** `[[0, 0, 0, 0], [1, 0, 1, 0], [0, 1, 1, 0], [0, 0, 0, 0]]`

* **Output:** `3`

### 183. Zigzag Level Order Traversal of a Binary Tree

**The Problem:**
Given the `root` of a binary tree, return the **zigzag level order traversal** of its nodes' values (left-to-right on level 0, right-to-left on level 1, alternating each level).

**How to approach this (Prompt):**

* **Step 1:** If `root is None`, return `[]`. Initialize `queue = deque([root])`, `result = []`, and `left_to_right = True`.

* **Step 2:** While `queue` is non-empty, capture `level_size = len(queue)` and create `level_vals = []`.

* **Step 3:** Pop `level_size` nodes, appending `node.val` to `level_vals` and enqueuing `node.left` and `node.right`.

* **Step 4:** Append `level_vals` (or `level_vals[::-1]` if not `left_to_right`) to `result`, flip `left_to_right = not left_to_right`, and return `result`.

**Example:**

* **Input:** Tree `[3, 9, 20, None, None, 15, 7]`

* **Output:** `[[3], [20, 9], [15, 7]]`

### 184. Accounts Merge (Connected Components / Union-Find)

**The Problem:**
Given a list of `accounts` where `accounts[i] = [name, email1, email2, ...]`, merge accounts belonging to the same person (two accounts belong to the same person if they share at least one common email) and return sorted emails per account.

**How to approach this (Prompt):**

* **Step 1:** Build an undirected graph connecting the first email of each account to every other email in that account, and map each email to its owner's `name`.

* **Step 2:** Initialize `visited = set()` and `merged_accounts = []`.

* **Step 3:** Loop through every `email` in `email_to_name`: if unvisited, run DFS/BFS to gather all connected emails into a component list.

* **Step 4:** Append `[email_to_name[email]] + sorted(component)` to `merged_accounts` and return it.

**Example:**

* **Input:** `[["John", "a@m.com", "b@m.com"], ["John", "b@m.com", "c@m.com"], ["Mary", "d@m.com"]]`

* **Output:** `[["John", "a@m.com", "b@m.com", "c@m.com"], ["Mary", "d@m.com"]]`

## Part 3: Advanced Challenges (185–200)

### 185. Redundant Connection (Cycle-Creating Edge in Undirected Graph)

**The Problem:**
A tree of `n` nodes had one extra undirected edge added, creating a cycle. Given `edges`, return the edge that can be removed so the resulting graph is a tree (if multiple answers exist, return the one occurring **last** in the input).

**How to approach this (Prompt):**

* **Step 1:** Initialize Union-Find with `parent = list(range(len(edges) + 1))`.

* **Step 2:** Write `find(x)` with path compression returning the root representative of `x`.

* **Step 3:** Loop through `[u, v]` in `edges`: compute `root_u = find(u)` and `root_v = find(v)`.

* **Step 4:** If `root_u == root_v`, `u` and `v` are already connected—this edge completes the cycle, so return `[u, v]`; otherwise union them (`parent[root_v] = root_u`).

**Example:**

* **Input:** `[[1, 2], [1, 3], [2, 3]]`

* **Output:** `[2, 3]`

### 186. Network Delay Time (Dijkstra's Algorithm)

**The Problem:**
You are given `n` network nodes (`1` to `n`), directed weighted edges `times = [[u, v, w], ...]`, and a signal source `k`. Return the minimum time it takes for **all `n` nodes** to receive the signal, or `-1` if some node is unreachable.

**How to approach this (Prompt):**

* **Step 1:** Build an adjacency dictionary `graph[u].append((v, w))`, initialize `min_heap = [(0, k)]`, and create `dist = {}`.

* **Step 2:** Loop `while min_heap` and pop `(time, node)` using `heapq.heappop`.

* **Step 3:** If `node in dist`, skip it; otherwise set `dist[node] = time` and push `(time + weight, neighbor)` for every unvisited neighbor.

* **Step 4:** After the heap empties, return `max(dist.values())` if `len(dist) == n` else `-1`.

**Example:**

* **Input:** `times = [[2, 1, 1], [2, 3, 1], [3, 4, 1]]`, `n = 4`, `k = 2`

* **Output:** `2`

### 187. Stone Game / Predict the Winner (Minimax Game Theory DP)

**The Problem:**
Two players take turns picking a number from either end of a list `nums`, adding it to their score. Assuming both players play **optimally**, return `True` if Player 1 can win or tie.

**How to approach this (Prompt):**

* **Step 1:** Define `dp[i][j]` as the maximum **net score advantage** (current player minus opponent) achievable from subarray `nums[i : j + 1]`.

* **Step 2:** Initialize base cases `dp[i][i] = nums[i]` for all `i`.

* **Step 3:** Loop `length` from `2` to `n`, `i` from `0` to `n - length`, and `j = i + length - 1`.

* **Step 4:** Apply the minimax recurrence: `dp[i][j] = max(nums[i] - dp[i + 1][j], nums[j] - dp[i][j - 1])`. Return `dp[0][n - 1] >= 0`.

**Example:**

* **Input:** `[1, 5, 233, 7]`

* **Output:** `True`

### 188. Minimum Window Subsequence

**The Problem:**
Given strings `s1` and `s2`, find the **minimum contiguous substring** `W` of `s1` such that `s2` is a **subsequence** of `W`. If none exists, return `""`.

**How to approach this (Prompt):**

* **Step 1:** Use a two-pointer forward-and-backward scan: scan `s1` forward with `i` while matching characters of `s2` with pointer `j`.

* **Step 2:** Once `j == len(s2)`, `i` marks the right end of a valid window. Now scan **backward** from `i` while decrementing `j` until `j < 0` to find the tightest possible left boundary `start`.

* **Step 3:** Compare `i - start + 1` with your shortest recorded window and update if smaller.

* **Step 4:** Reset `i = start + 1` and `j = 0` to search for any shorter valid windows further right.

**Example:**

* **Input:** `s1 = "abcdebdde"`, `s2 = "bde"`

* **Output:** `"bcde"`

### 189. Scramble String (Memoized Divide & Conquer)

**The Problem:**
A string `s1` can be scrambled into `s2` by recursively splitting it into two non-empty substrings and optionally swapping the two children. Given two strings of equal length, return `True` if `s2` is a scrambled string of `s1`.

**How to approach this (Prompt):**

* **Step 1:** Decorate a recursive helper `is_scramble(a, b)` with `@functools.lru_cache(None)`.

* **Step 2:** Base cases: if `a == b`, return `True`. If `sorted(a) != sorted(b)` (character counts differ), prune immediately and return `False`.

* **Step 3:** Loop split index `i` from `1` to `len(a) - 1`.

* **Step 4:** Check both unswapped (`is_scramble(a[:i], b[:i]) and is_scramble(a[i:], b[i:])`) and swapped (`is_scramble(a[:i], b[-i:]) and is_scramble(a[i:], b[:-i])`) cases, returning `True` if either succeeds.

**Example:**

* **Input:** `s1 = "great"`, `s2 = "rgeat"`

* **Output:** `True`

### 190. Maximal Rectangle in a Binary Matrix

**The Problem:**
Given an `m x n` binary matrix filled with `'0'`s and `'1'`s, find the **largest rectangle** containing only `'1'`s and return its area.

**How to approach this (Prompt):**

* **Step 1:** Reduce this 2D problem to 1D **Largest Rectangle in Histogram** row by row: maintain `heights = [0] * n`.

* **Step 2:** For each row in `matrix`, update `heights[c] = heights[c] + 1` if `matrix[r][c] == '1'`, else reset `heights[c] = 0`.

* **Step 3:** Run the monotonic stack histogram algorithm on `heights` after each row to compute the largest rectangle ending at that row.

* **Step 4:** Track and return the maximum area across all rows.

**Example:**

* **Input:** `[["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]`

* **Output:** `6`

### 191. Shortest Path Visiting All Nodes (Bitmask BFS)

**The Problem:**
Given an undirected connected graph of `n` nodes (`0` to `n - 1`), return the length of the **shortest path** that visits every node at least once (you may revisit nodes and reuse edges).

**How to approach this (Prompt):**

* **Step 1:** Represent the set of visited nodes as an `n`-bit integer bitmask where `target_mask = (1 << n) - 1`.

* **Step 2:** Initialize a BFS `deque([(i, 1 << i, 0) for i in range(n)])` (`(node, mask, steps)`) and `visited = {(i, 1 << i) for i in range(n)}`.

* **Step 3:** Pop `(u, mask, steps)`: if `mask == target_mask`, return `steps`.

* **Step 4:** For each neighbor `v` of `u`, compute `next_mask = mask | (1 << v)`. If `(v, next_mask)` is not in `visited`, add it and enqueue `(v, next_mask, steps + 1)`.

**Example:**

* **Input:** `graph = [[1, 2, 3], [0], [0], [0]]`

* **Output:** `4` *(Path: `1 -> 0 -> 2 -> 0 -> 3`)*

### 192. Minimum Number of Refueling Stops (Max-Heap Greedy)

**The Problem:**
A car travels `target` miles east starting with `startFuel`. Along the way are `stations = [[position, fuel], ...]`. Return the **minimum number of refueling stops** to reach `target`, or `-1` if impossible.

**How to approach this (Prompt):**

* **Step 1:** Append `[target, 0]` to `stations`, initialize a max-heap `available_fuel = []` (storing negative fuel values), `stops = 0`, and `fuel = startFuel`.

* **Step 2:** Loop through `[pos, station_fuel]` in `stations`.

* **Step 3:** While `fuel < pos` (we don't have enough fuel to reach this station): if `available_fuel` is empty, return `-1`; otherwise refuel from the largest passed station (`fuel += -heapq.heappop(available_fuel)`) and increment `stops += 1`.

* **Step 4:** Push `-station_fuel` onto `available_fuel` and return `stops` after reaching `target`.

**Example:**

* **Input:** `target = 100`, `startFuel = 10`, `stations = [[10, 60], [20, 30], [30, 30], [60, 40]]`

* **Output:** `2`

### 193. Number of Atoms (Chemical Formula Parser)

**The Problem:**
Given a chemical formula string like `"K4(ON(SO3)2)2"`, return a sorted string representation of all atom counts (`"K4N2O14S4"`—counts of `1` are omitted).

**How to approach this (Prompt):**

* **Step 1:** Maintain a `stack = [defaultdict(int)]` where each dictionary holds atom counts for the current parenthesis scope, and index `i = 0`.

* **Step 2:** On `'('`, push a new `defaultdict(int)` onto `stack`. On `')'`, parse the multiplier after `')'`, pop the top dictionary, and merge `count * mult` into `stack[-1]`.

* **Step 3:** On an uppercase letter, parse the full element name (uppercase + any lowercase letters) and optional trailing integer count (default `1`), adding it to `stack[-1]`.

* **Step 4:** Sort `stack[0].items()` alphabetically by element name and format each as `f"{atom}{count if count > 1 else ''}"`.

**Example:**

* **Input:** `"Mg(OH)2"`

* **Output:** `"H2MgO2"`

### 194. Split Array With Same Average (Meet-in-the-Middle)

**The Problem:**
Given an integer list `nums`, return `True` if you can move elements into two non-empty lists `A` and `B` such that `average(A) == average(B)`.

**How to approach this (Prompt):**

* **Step 1:** Notice that if `average(A) == average(B) == total_sum / n`, subtracting `total_sum / n` from every element reduces the problem to finding a non-empty proper subset summing to `0`.

* **Step 2:** Scale all numbers by `n` to stay in exact integer arithmetic: `shifted = [x * n - total_sum for x in nums]`.

* **Step 3:** Split `shifted` into two halves and generate all subset sums of the left half (`left_sums`) and right half (`right_sums`) using **Meet-in-the-Middle**.

* **Step 4:** Check if `0` is in `left_sums` or `right_sums`, or if any `s` in `left_sums` has `-s` in `right_sums` (excluding taking the entire array).

**Example:**

* **Input:** `[1, 2, 3, 4, 5, 6, 7, 8]`

* **Output:** `True` *(`[1, 4, 5, 8]` and `[2, 3, 6, 7]` both have average `4.5`)*

### 195. Frog Jump (Stone Crossing DP)

**The Problem:**
A frog starts on stone `0` with a first jump of `1` unit. If its last jump was `k` units, its next jump must be `k - 1`, `k`, or `k + 1` units forward. Given sorted stone positions `stones`, return `True` if the frog can land on the last stone.

**How to approach this (Prompt):**

* **Step 1:** Map each stone position to a set of valid jump sizes that can land on it: `dp = {stone: set() for stone in stones}` with `dp[0].add(0)`.

* **Step 2:** Loop through each `stone` in `stones` and each `k` in `dp[stone]`.

* **Step 3:** Test `step` in `(k - 1, k, k + 1)`: if `step > 0` and `stone + step in dp`, add `step` to `dp[stone + step]`.

* **Step 4:** Return `len(dp[stones[-1]]) > 0`.

**Example:**

* **Input:** `[0, 1, 3, 5, 6, 8, 12, 17]`

* **Output:** `True`

### 196. Freedom Trail (Ring Spelling DP)

**The Problem:**
Given a circular string `ring` (initially aligned at index `0` at 12:00) and a `key` string, each rotation by 1 step or button press costs `1` step. Return the **minimum total steps** to spell all characters in `key`.

**How to approach this (Prompt):**

* **Step 1:** Precompute all indices in `ring` for every character: `char_indices = defaultdict(list)`.

* **Step 2:** Use memoized recursion `dp(ring_idx, key_idx)`: if `key_idx == len(key)`, return `0`.

* **Step 3:** For each target position `pos` in `char_indices[key[key_idx]]`, compute circular distance `diff = abs(ring_idx - pos)` and `step_cost = min(diff, len(ring) - diff) + 1`.

* **Step 4:** Return the minimum of `step_cost + dp(pos, key_idx + 1)` across all candidate positions.

**Example:**

* **Input:** `ring = "godding"`, `key = "gd"`

* **Output:** `4`

### 197. Minimum Cost to Hire K Workers

**The Problem:**
There are `n` workers with `quality[i]` and minimum `wage[i]`. Every hired worker in a group of `k` must be paid proportionally to their quality (`wage_ratio = pay / quality`) and at least their minimum `wage[i]`. Return the **least money** needed to form a valid group of `k` workers.

**How to approach this (Prompt):**

* **Step 1:** Sort workers by their minimum acceptable ratio `wage[i] / quality[i]` ascending—the highest ratio in any group dictates the pay rate for the entire group.

* **Step 2:** Maintain a max-heap `max_quality = []` (storing `-q`) and `quality_sum = 0`, plus `min_cost = float('inf')`.

* **Step 3:** Loop through `(ratio, q)` in sorted workers: push `-q` to the heap and add `q` to `quality_sum`. If `len(max_quality) > k`, pop the largest quality and subtract it from `quality_sum`.

* **Step 4:** Whenever `len(max_quality) == k`, update `min_cost = min(min_cost, ratio * quality_sum)`. Return `min_cost`.

**Example:**

* **Input:** `quality = [10, 20, 5]`, `wage = [70, 50, 30]`, `k = 2`

* **Output:** `105.0`

### 198. Count Vowels Permutation (State Machine DP)

**The Problem:**
Given an integer `n`, count how many strings of length `n` can be formed using `'a', 'e', 'i', 'o', 'u'` following strict adjacency rules (`'a'->'e'`, `'e'->'a'/'i'`, `'i'` cannot precede `'i'`, `'o'->'i'/'u'`, `'u'->'a'`), modulo $10^9 + 7$.

**How to approach this (Prompt):**

* **Step 1:** Initialize counts for strings of length `1`: `a = e = i = o = u = 1`, `MOD = 10**9 + 7`.

* **Step 2:** Loop `n - 1` times, computing next-step counts based on which vowels can precede each letter.

* **Step 3:** Update simultaneously: `next_a = (e + i + u) % MOD`, `next_e = (a + i) % MOD`, `next_i = (e + o) % MOD`, `next_o = i % MOD`, `next_u = (i + o) % MOD`.

* **Step 4:** Return `(a + e + i + o + u) % MOD`.

**Example:**

* **Input:** `n = 2`

* **Output:** `10`

### 199. Kth Smallest Element in a Sorted Matrix

**The Problem:**
Given an `n x n` matrix where **each row and each column is sorted in ascending order**, return the `k`th smallest element in the matrix.

**How to approach this (Prompt):**

* **Step 1:** Use **Binary Search on Value Range**: `low = matrix[0][0]` and `high = matrix[-1][-1]`.

* **Step 2:** Write a staircase helper `count_less_equal(mid)` starting at bottom-left `(n - 1, 0)`: if `matrix[r][c] <= mid`, all `r + 1` elements above it in column `c` are also $\le mid$—add `r + 1` and move `c += 1`; otherwise move `r -= 1`.

* **Step 3:** While `low < high`, compute `mid = (low + high) // 2`.

* **Step 4:** If `count_less_equal(mid) < k`, set `low = mid + 1`; else set `high = mid`. Return `low`.

**Example:**

* **Input:** `matrix = [[1, 5, 9], [10, 11, 13], [12, 13, 15]]`, `k = 8`

* **Output:** `13`

### 200. Basic Calculator III (With `+`, `-`, `*`, `/`, and Nested Parentheses)

**The Problem:**
Implement a full expression evaluator supporting non-negative integers, `'+'`, `'-'`, `'*'`, `'/'` (truncating toward zero), and nested parentheses `'('`, `')'` in $O(n)$ time.

**How to approach this (Prompt):**

* **Step 1:** Convert the string into a `collections.deque` of characters so recursive sub-expressions inside `'(' ... ')'` consume characters cleanly from the front.

* **Step 2:** Write a recursive `evaluate(tokens)` function maintaining `stack = []`, `num = 0`, and `prev_op = '+'`.

* **Step 3:** Pop `ch = tokens.popleft()`: if `ch.isdigit()`, update `num = num * 10 + int(ch)`. If `ch == '('`, set `num = evaluate(tokens)`.

* **Step 4:** Whenever `ch` is an operator, `')'`, or `tokens` is empty, apply `prev_op` to `stack` (`+num`, `-num`, `stack.pop() * num`, or `int(stack.pop() / num)`), reset `num = 0`, set `prev_op = ch`, and `break` if `ch == ')'`. Return `sum(stack)`.

**Example:**

* **Input:** `"2*(5+5*2)/3+(6/2+8)"`

* **Output:** `21`