# 50 More Python Programming Challenges (01–50: Basic to Advanced)

A curated collection of 50 Python programming challenges arranged progressively from fundamental syntax to advanced algorithms and data structures. Each challenge includes a clear problem statement, a step-by-step approach prompt, and an example—without giving away the code solution.

---

## Part 1: Basic Challenges (1–17)

### 1. Vowel Counter & Filter
**The Problem:**
Write a program that takes a sentence from the user, counts how many vowels (`a, e, i, o, u`) are in it (ignoring case), and creates a new string with all the vowels removed.

**How to approach this (Prompt):**
*   **Step 1:** Define a string or list containing all lowercase vowels: `"aeiou"`.
*   **Step 2:** Create a counter variable set to `0` and an empty string to store the result.
*   **Step 3:** Loop through every character in the user's input sentence one by one.
*   **Step 4:** Convert the current character to lowercase (`.lower()`) and check if it is in your vowel list. If yes, increment the counter; otherwise, append the original character to your result string.

**Example:**
*   **Input:** `"Hello Python World"`
*   **Output:** Vowel count: `4`, Without vowels: `"Hll Pythn Wrld"`

---

### 2. Sum of Even Numbers in a Range
**The Problem:**
Write a program that takes two positive integers—a `start` number and an `end` number—and calculates the sum of all **even** numbers between them (inclusive).

**How to approach this (Prompt):**
*   **Step 1:** Ask the user for two integers (`start` and `end`) and convert both inputs using `int()`.
*   **Step 2:** Create a variable called `total` and set it to `0`.
*   **Step 3:** Use a `for` loop with `range(start, end + 1)` to visit every number from `start` up to `end`.
*   **Step 4:** Inside the loop, check if `number % 2 == 0`. If true, add that number to `total`. Print `total` after the loop finishes.

**Example:**
*   **Input:** `start = 3`, `end = 10`
*   **Output:** `28` *(4 + 6 + 8 + 10)*

---

### 3. Palindrome Checker (Ignoring Spaces & Case)
**The Problem:**
Write a program that takes a phrase or sentence and checks whether it is a **palindrome** (reads the same forward and backward), ignoring spaces and case. Return `True` or `False`.

**How to approach this (Prompt):**
*   **Step 1:** Convert the input string to lowercase using `.lower()`.
*   **Step 2:** Remove all spaces from the string using `.replace(" ", "")`.
*   **Step 3:** Create a reversed version of this cleaned string using slice notation (`cleaned_string[::-1]`).
*   **Step 4:** Compare the cleaned string with its reversed version using `==` and print the boolean result.

**Example:**
*   **Input:** `"Nurse Run"`
*   **Output:** `True`

---

### 4. Second Largest Unique Number
**The Problem:**
Given a list of integers, find and print the **second largest** unique number. If the list does not have at least two distinct numbers, print `"None"`.

**How to approach this (Prompt):**
*   **Step 1:** Convert the list into a `set` to remove duplicates, then convert it back into a `list`.
*   **Step 2:** Check if `len(unique_list) < 2`. If so, print `"None"` and stop.
*   **Step 3:** Sort the unique list in ascending order using `.sort()`.
*   **Step 4:** Access and print the second-to-last element using negative indexing (`unique_list[-2]`).

**Example:**
*   **Input:** `[12, 35, 1, 10, 34, 35]`
*   **Output:** `34`

---

### 5. Word Frequency Counter
**The Problem:**
Write a program that takes a sentence, splits it into individual words (ignoring case and edge punctuation), and prints a dictionary showing how many times each word appears.

**How to approach this (Prompt):**
*   **Step 1:** Convert the sentence to lowercase using `.lower()` and split it into a list using `.split()`.
*   **Step 2:** Create an empty dictionary `{}` to store words and their counts.
*   **Step 3:** Loop through the words and strip edge punctuation using `.strip(".,!?")`.
*   **Step 4:** Increment the word's count in the dictionary if it exists, or initialize it to `1` if it doesn't.

**Example:**
*   **Input:** `"Code fast, code clean, and test fast!"`
*   **Output:** `{'code': 2, 'fast': 2, 'clean': 1, 'and': 1, 'test': 1}`

---

### 6. Find the Missing Number
**The Problem:**
Given a list containing `n` distinct numbers taken from the range `0` to `n`, find and print the single missing number.

**How to approach this (Prompt):**
*   **Step 1:** Find `n` using `len(nums)`.
*   **Step 2:** Calculate the expected sum of numbers from `0` to `n` using `n * (n + 1) // 2`.
*   **Step 3:** Calculate the actual sum of the list using `sum(nums)`.
*   **Step 4:** Subtract the actual sum from the expected sum to reveal the missing number.

**Example:**
*   **Input:** `[3, 0, 1]`
*   **Output:** `2`

---

### 7. FizzBuzz with a Custom Twist
**The Problem:**
Print numbers from `1` to `n`. For multiples of `3` print `"Fizz"`, for multiples of `5` print `"Buzz"`, and for multiples of both `3` and `5` print `"FizzBuzz"`.

**How to approach this (Prompt):**
*   **Step 1:** Read integer `n` from the user.
*   **Step 2:** Loop through `range(1, n + 1)`.
*   **Step 3:** Check `number % 3 == 0 and number % 5 == 0` first to print `"FizzBuzz"`.
*   **Step 4:** Use `elif` branches for `% 3 == 0` and `% 5 == 0`, and `else` to print the number itself.

**Example:**
*   **Input:** `n = 5`
*   **Output:** `1, 2, Fizz, 4, Buzz`

---

### 8. Prime Number Finder in a Range
**The Problem:**
Take two positive integers `start` and `end`, and print a list of all **prime numbers** between them (inclusive).

**How to approach this (Prompt):**
*   **Step 1:** Read `start` and `end` and initialize `primes = []`.
*   **Step 2:** Loop through `num` in `range(start, end + 1)`, skipping numbers `< 2`.
*   **Step 3:** Set `is_prime = True` and test divisors `d` from `2` up to `int(num ** 0.5) + 1`.
*   **Step 4:** If `num % d == 0`, set `is_prime = False` and `break`. If `is_prime` remains `True`, append `num` to `primes`.

**Example:**
*   **Input:** `start = 10`, `end = 25`
*   **Output:** `[11, 13, 17, 19, 23]`

---

### 9. Run-Length String Compressor
**The Problem:**
Compress consecutive repeated uppercase characters in a string into the character followed by its count (e.g., `"AAABBC"` becomes `"A3B2C1"`).

**How to approach this (Prompt):**
*   **Step 1:** Handle an empty string edge case; otherwise, initialize `compressed = []` and `count = 1`.
*   **Step 2:** Loop through indices `1` to `len(text) - 1`.
*   **Step 3:** If `text[i] == text[i - 1]`, increment `count`.
*   **Step 4:** Otherwise, append `text[i - 1] + str(count)` to `compressed` and reset `count = 1`. Append the final character group after the loop and join with `"".join()`.

**Example:**
*   **Input:** `"AAABBBCCDAA"`
*   **Output:** `"A3B3C2D1A2"`

---

### 10. Armstrong Number Checker
**The Problem:**
Determine if a given positive integer is an **Armstrong number** (a number equal to the sum of its own digits each raised to the power of the total number of digits).

**How to approach this (Prompt):**
*   **Step 1:** Convert the integer to a string to easily count its digits (`power = len(str_num)`).
*   **Step 2:** Initialize `total = 0`.
*   **Step 3:** Loop through each character in the string, convert it back to `int`, raise it to `power` (`digit ** power`), and add it to `total`.
*   **Step 4:** Compare `total == original_number` and print `True` or `False`.

**Example:**
*   **Input:** `153`
*   **Output:** `True` *(Explanation: $1^3 + 5^3 + 3^3 = 1 + 125 + 27 = 153$)*

---

### 11. Title Case Converter Without `.title()`
**The Problem:**
Write a function that converts a sentence so that the first letter of every word is capitalized and the remaining letters are lowercase, **without** using Python's built-in `.title()` method.

**How to approach this (Prompt):**
*   **Step 1:** Split the input sentence into a list of words using `.split(" ")`.
*   **Step 2:** Create an empty list `capitalized_words = []`.
*   **Step 3:** For each non-empty word, take `word[0].upper() + word[1:].lower()` and append it to your list.
*   **Step 4:** Rejoin the words into a single sentence using `" ".join(capitalized_words)`.

**Example:**
*   **Input:** `"pYtHoN iS aWeSoMe"`
*   **Output:** `"Python Is Awesome"`

---

### 12. List Intersection Without Duplicates
**The Problem:**
Given two lists of integers, return a sorted list of elements that appear in **both** lists, with no duplicate values.

**How to approach this (Prompt):**
*   **Step 1:** Convert the first list into a `set` (`set1 = set(list1)`).
*   **Step 2:** Convert the second list into a `set` (`set2 = set(list2)`).
*   **Step 3:** Use the set intersection operator `&` (`common = set1 & set2`) to find shared elements.
*   **Step 4:** Convert the resulting set to a sorted list using `sorted(list(common))`.

**Example:**
*   **Input:** `list1 = [4, 9, 5, 4]`, `list2 = [9, 4, 9, 8, 4]`
*   **Output:** `[4, 9]`

---

### 13. Caesar Cipher Encoder
**The Problem:**
Encrypt a message by shifting each alphabetic letter forward by `k` positions in the alphabet (wrapping around from `'z'` to `'a'`), while keeping spaces, numbers, and punctuation unchanged.

**How to approach this (Prompt):**
*   **Step 1:** Create an empty list `result = []`.
*   **Step 2:** Loop through each character `ch` in the message and check `ch.isalpha()`.
*   **Step 3:** Determine the ASCII base (`ord('A')` for uppercase, `ord('a')` for lowercase) and compute the shifted character using `chr((ord(ch) - base + k) % 26 + base)`.
*   **Step 4:** Append shifted letters (or unchanged non-letters) to `result` and join them into a string.

**Example:**
*   **Input:** `text = "Hello, World!"`, `k = 3`
*   **Output:** `"Khoor, Zruog!"`

---

### 14. Move All Zeros to the End
**The Problem:**
Given a list of integers, move all `0`s to the end of the list while maintaining the relative order of the non-zero elements, modifying the list in-place.

**How to approach this (Prompt):**
*   **Step 1:** Initialize a pointer `insert_pos = 0` to track where the next non-zero element should go.
*   **Step 2:** Loop through each element `num` in `nums`.
*   **Step 3:** Whenever `num != 0`, place it at `nums[insert_pos]` and increment `insert_pos += 1`.
*   **Step 4:** After the first loop finishes, run a second loop from `insert_pos` to `len(nums) - 1`, filling the remaining positions with `0`.

**Example:**
*   **Input:** `[0, 1, 0, 3, 12]`
*   **Output:** `[1, 3, 12, 0, 0]`

---

### 15. Factorial & Trailing Zeros Counter
**The Problem:**
Given a non-negative integer `n`, calculate $n!$ (factorial) and count how many **trailing zeros** appear at the end of the resulting number.

**How to approach this (Prompt):**
*   **Step 1:** Compute the factorial using a loop multiplying numbers from `1` to `n` (or `math.factorial(n)`).
*   **Step 2:** Initialize a `zeros = 0` counter.
*   **Step 3:** Use a `while factorial % 10 == 0` loop: inside it, increment `zeros += 1` and divide `factorial //= 10` to strip off the last digit.
*   **Step 4:** Print both the factorial and the trailing zero count.

**Example:**
*   **Input:** `n = 10`
*   **Output:** Factorial: `3628800`, Trailing zeros: `2`

---

### 16. Dictionary Inverter (Handling Duplicate Values)
**The Problem:**
Given a dictionary mapping keys to values, invert it so that each original value becomes a key mapping to a **list** of all original keys that had that value.

**How to approach this (Prompt):**
*   **Step 1:** Create an empty dictionary `inverted = {}`.
*   **Step 2:** Loop through `key, value` pairs using `original_dict.items()`.
*   **Step 3:** Check if `value` is already a key in `inverted`. If not, set `inverted[value] = []`.
*   **Step 4:** Append `key` to `inverted[value]` and return `inverted`.

**Example:**
*   **Input:** `{'a': 1, 'b': 2, 'c': 1}`
*   **Output:** `{1: ['a', 'c'], 2: ['b']}`

---

### 17. Roman Numeral to Integer Converter
**The Problem:**
Convert a valid Roman numeral string (e.g., `"MCMXCIV"`) into its corresponding integer value.

**How to approach this (Prompt):**
*   **Step 1:** Create a dictionary mapping single symbols to values: `{'I': 1, 'V': 5, 'X': 10, 'L': 50, 'C': 100, 'D': 500, 'M': 1000}`.
*   **Step 2:** Initialize `total = 0` and loop through indices `i` from `0` to `len(s) - 1`.
*   **Step 3:** Check if `i + 1 < len(s)` and `values[s[i]] < values[s[i + 1]]` (which handles subtractive pairs like `IV` or `CM`).
*   **Step 4:** If smaller than the next symbol, subtract `values[s[i]]` from `total`; otherwise, add `values[s[i]]` to `total`.

**Example:**
*   **Input:** `"MCMXCIV"`
*   **Output:** `1994`

---

## Part 2: Intermediate Challenges (18–34)

### 18. First Non-Repeating Character
**The Problem:**
Given a string of lowercase letters, find and print the **first** character that appears only once in the entire string. If every character repeats, print `"None"`.

**How to approach this (Prompt):**
*   **Step 1:** Create an empty dictionary `{}` to count character frequencies.
*   **Step 2:** Loop through the string once to populate character counts.
*   **Step 3:** Loop through the string a **second time** in original order.
*   **Step 4:** Print the first character whose dictionary count equals `1` and `break` immediately.

**Example:**
*   **Input:** `"swiss"`
*   **Output:** `"w"`

---

### 19. Group Anagrams Together
**The Problem:**
Given a list of words, group together all words that are **anagrams** of each other (rearrangements of the exact same letters).

**How to approach this (Prompt):**
*   **Step 1:** Create an empty dictionary `{}` where keys are sorted letter signatures and values are lists of words.
*   **Step 2:** Loop through each word in the list.
*   **Step 3:** Sort the characters of the word and join them (`"".join(sorted(word))`) to create the key.
*   **Step 4:** Append the original word to `groups[key]` (initializing an empty list if needed) and return `list(groups.values())`.

**Example:**
*   **Input:** `["eat", "tea", "tan", "ate", "nat", "bat"]`
*   **Output:** `[["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]`

---

### 20. Product of Array Except Self
**The Problem:**
Given a list of integers `nums`, return a new list where each element at index `i` is the product of all elements in `nums` except `nums[i]`, **without using division**.

**How to approach this (Prompt):**
*   **Step 1:** Initialize `result = [1] * len(nums)`.
*   **Step 2:** Do a left-to-right pass with `prefix = 1`: set `result[i] = prefix`, then multiply `prefix *= nums[i]`.
*   **Step 3:** Do a right-to-left pass with `suffix = 1` from `len(nums) - 1` down to `0`.
*   **Step 4:** Multiply `result[i] *= suffix`, then update `suffix *= nums[i]`.

**Example:**
*   **Input:** `[1, 2, 3, 4]`
*   **Output:** `[24, 12, 8, 6]`

---

### 21. Valid Parentheses & Brackets
**The Problem:**
Given a string containing `'('`, `')'`, `'{'`, `'}'`, `'['`, and `']'`, determine whether the brackets are balanced and properly nested.

**How to approach this (Prompt):**
*   **Step 1:** Create an empty list `stack = []` and a closing-to-opening map `{')': '(', '}': '{', ']': '['}`.
*   **Step 2:** Loop through each character in the string.
*   **Step 3:** Push opening brackets onto `stack` using `.append()`.
*   **Step 4:** For closing brackets, return `False` if `stack` is empty or `stack.pop()` does not match the expected opening bracket. At the end, return `len(stack) == 0`.

**Example:**
*   **Input:** `"{[()]}"`
*   **Output:** `True`

---

### 22. Merge Overlapping Intervals
**The Problem:**
Given a list of intervals `[start, end]`, merge all overlapping intervals and return a list of non-overlapping intervals covering the same ranges.

**How to approach this (Prompt):**
*   **Step 1:** Sort the intervals by start time: `intervals.sort(key=lambda x: x[0])`.
*   **Step 2:** Initialize `merged = [intervals[0]]`.
*   **Step 3:** Loop through the remaining intervals and compare `current_start` with `merged[-1][1]`.
*   **Step 4:** If `current_start <= merged[-1][1]`, update `merged[-1][1] = max(merged[-1][1], current_end)`; otherwise, append the current interval to `merged`.

**Example:**
*   **Input:** `[[1, 3], [2, 6], [8, 10], [15, 18]]`
*   **Output:** `[[1, 6], [8, 10], [15, 18]]`

---

### 23. Rotate a 2D Matrix 90 Degrees Clockwise
**The Problem:**
Given an `N x N` 2D list of integers, rotate the matrix by **90 degrees clockwise** in-place.

**How to approach this (Prompt):**
*   **Step 1:** Get `n = len(matrix)`. Break the rotation into two steps: transpose, then reverse each row.
*   **Step 2:** Loop `i` from `0` to `n - 1` and `j` from `i + 1` to `n - 1`.
*   **Step 3:** Swap `matrix[i][j]` and `matrix[j][i]`.
*   **Step 4:** Loop through every row in `matrix` and call `row.reverse()`.

**Example:**
*   **Input:** `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]`
*   **Output:** `[[7, 4, 1], [8, 5, 2], [9, 6, 3]]`

---

### 24. Subarray Sum Equals K
**The Problem:**
Given a list of integers `nums` (which can include negative numbers) and an integer `k`, find the total number of continuous subarrays whose elements sum to `k`.

**How to approach this (Prompt):**
*   **Step 1:** Initialize `prefix_counts = {0: 1}`, `current_sum = 0`, and `count = 0`.
*   **Step 2:** Loop through each number in `nums` and add it to `current_sum`.
*   **Step 3:** If `current_sum - k` is in `prefix_counts`, add `prefix_counts[current_sum - k]` to `count`.
*   **Step 4:** Increment `prefix_counts[current_sum]` by `1` and continue.

**Example:**
*   **Input:** `nums = [1, 2, 3, -2, 2]`, `k = 3`
*   **Output:** `4`

---

### 25. Spiral Matrix Traversal
**The Problem:**
Given an `m x n` 2D matrix, return all elements in clockwise spiral order starting from the top-left corner.

**How to approach this (Prompt):**
*   **Step 1:** Set boundaries `top = 0`, `bottom = len(matrix) - 1`, `left = 0`, `right = len(matrix[0]) - 1`, and `result = []`.
*   **Step 2:** Run a `while top <= bottom and left <= right` loop.
*   **Step 3:** Traverse left-to-right along `top` (`top += 1`), then top-to-bottom along `right` (`right -= 1`).
*   **Step 4:** If `top <= bottom`, traverse right-to-left along `bottom` (`bottom -= 1`). If `left <= right`, traverse bottom-to-top along `left` (`left += 1`).

**Example:**
*   **Input:** `[[1, 2, 3], [4, 5, 6], [7, 8, 9]]`
*   **Output:** `[1, 2, 3, 6, 9, 8, 7, 4, 5]`

---

### 26. Top K Frequent Elements
**The Problem:**
Given a list of integers `nums` and an integer `k`, return the `k` most frequently occurring elements.

**How to approach this (Prompt):**
*   **Step 1:** Count frequencies of each number using a dictionary or `Counter`.
*   **Step 2:** Create `buckets = [[] for _ in range(len(nums) + 1)]` where index `f` stores numbers appearing `f` times.
*   **Step 3:** Populate `buckets` from your frequency map.
*   **Step 4:** Loop backward from the highest bucket index and collect elements into `result` until `len(result) == k`.

**Example:**
*   **Input:** `nums = [1, 1, 1, 2, 2, 3]`, `k = 2`
*   **Output:** `[1, 2]`

---

### 27. Longest Substring Without Repeating Characters
**The Problem:**
Given a string `s`, find the **length** of the longest contiguous substring that contains no duplicate characters.

**How to approach this (Prompt):**
*   **Step 1:** Use a sliding window with `left = 0`, `max_len = 0`, and a dictionary `last_seen = {}` mapping characters to their most recent index.
*   **Step 2:** Loop `right` from `0` to `len(s) - 1`.
*   **Step 3:** If `s[right]` is in `last_seen` and `last_seen[s[right]] >= left`, jump `left` to `last_seen[s[right]] + 1`.
*   **Step 4:** Update `last_seen[s[right]] = right` and update `max_len = max(max_len, right - left + 1)`.

**Example:**
*   **Input:** `"abcabcbb"`
*   **Output:** `3` *(Explanation: `"abc"` has length 3.)*

---

### 28. Container With Most Water
**The Problem:**
Given a list `height` where each element represents a vertical line at index `i`, find two lines that together with the x-axis form a container holding the **maximum amount of water**.

**How to approach this (Prompt):**
*   **Step 1:** Set two pointers: `left = 0` and `right = len(height) - 1`, and `max_area = 0`.
*   **Step 2:** While `left < right`, calculate `width = right - left` and `h = min(height[left], height[right])`.
*   **Step 3:** Update `max_area = max(max_area, width * h)`.
*   **Step 4:** Move whichever pointer points to the shorter line inward (`left += 1` if `height[left] < height[right]` else `right -= 1`).

**Example:**
*   **Input:** `[1, 8, 6, 2, 5, 4, 8, 3, 7]`
*   **Output:** `49`

---

### 29. Three Sum (Unique Triplets Summing to Zero)
**The Problem:**
Given a list of integers `nums`, find all **unique triplets** `[nums[i], nums[j], nums[k]]` such that `i != j != k` and `nums[i] + nums[j] + nums[k] == 0`.

**How to approach this (Prompt):**
*   **Step 1:** Sort `nums` in ascending order and initialize `triplets = []`.
*   **Step 2:** Loop `i` from `0` to `len(nums) - 3`. Skip duplicate values for `i` (`if i > 0 and nums[i] == nums[i - 1]: continue`).
*   **Step 3:** Use two pointers `left = i + 1` and `right = len(nums) - 1`. Compute `total = nums[i] + nums[left] + nums[right]`.
*   **Step 4:** If `total < 0`, move `left += 1`; if `total > 0`, move `right -= 1`; if `total == 0`, record the triplet and advance both pointers past any duplicate values.

**Example:**
*   **Input:** `[-1, 0, 1, 2, -1, -4]`
*   **Output:** `[[-1, -1, 2], [-1, 0, 1]]`

---

### 30. Daily Temperatures (Monotonic Stack)
**The Problem:**
Given a list of daily temperatures, return a list `answer` where `answer[i]` is the number of days you have to wait after day `i` to get a warmer temperature. If there is no future warmer day, put `0`.

**How to approach this (Prompt):**
*   **Step 1:** Create `answer = [0] * len(temperatures)` and an empty `stack = []` that will store indices of unresolved days.
*   **Step 2:** Loop through `i, temp` using `enumerate(temperatures)`.
*   **Step 3:** While `stack` is not empty and `temp > temperatures[stack[-1]]`, pop `prev_day = stack.pop()` and set `answer[prev_day] = i - prev_day`.
*   **Step 4:** Push the current index `i` onto `stack` and return `answer` after the loop.

**Example:**
*   **Input:** `[73, 74, 75, 71, 69, 72, 76, 73]`
*   **Output:** `[1, 1, 4, 2, 1, 1, 0, 0]`

---

### 31. Search in a Rotated Sorted Array
**The Problem:**
A sorted list of distinct integers was rotated at an unknown pivot (e.g., `[4, 5, 6, 7, 0, 1, 2]`). Given a `target` value, return its index in $O(\log n)$ time, or `-1` if it is not present.

**How to approach this (Prompt):**
*   **Step 1:** Set `left = 0` and `right = len(nums) - 1` for binary search.
*   **Step 2:** While `left <= right`, find `mid = (left + right) // 2`. If `nums[mid] == target`, return `mid`.
*   **Step 3:** Determine which half is properly sorted: if `nums[left] <= nums[mid]`, the left half is sorted. Check if `nums[left] <= target < nums[mid]` to decide whether to search left (`right = mid - 1`) or right (`left = mid + 1`).
*   **Step 4:** Otherwise, the right half is sorted—check if `nums[mid] < target <= nums[right]` to narrow the search window accordingly.

**Example:**
*   **Input:** `nums = [4, 5, 6, 7, 0, 1, 2]`, `target = 0`
*   **Output:** `4`

---

### 32. Generate All Valid Parentheses Combinations
**The Problem:**
Given `n` pairs of parentheses, generate all combinations of well-formed parentheses.

**How to approach this (Prompt):**
*   **Step 1:** Create `result = []` and define a recursive helper `backtrack(current_str, open_count, close_count)`.
*   **Step 2:** Base case: if `len(current_str) == 2 * n`, append `current_str` to `result` and return.
*   **Step 3:** If `open_count < n`, call `backtrack(current_str + "(", open_count + 1, close_count)`.
*   **Step 4:** If `close_count < open_count`, call `backtrack(current_str + ")", open_count, close_count + 1)`. Start with `backtrack("", 0, 0)`.

**Example:**
*   **Input:** `n = 3`
*   **Output:** `["((()))", "(()())", "(())()", "()(())", "()()()"]`

---

### 33. Number of Islands in a Grid
**The Problem:**
Given a 2D grid of `'1'`s (land) and `'0'`s (water), count the total number of islands (groups of horizontally or vertically connected `'1'`s).

**How to approach this (Prompt):**
*   **Step 1:** Loop through every cell `(r, c)` in the grid with an `islands = 0` counter.
*   **Step 2:** Whenever you encounter `grid[r][c] == '1'`, increment `islands += 1` and trigger a DFS/BFS helper `sink(r, c)`.
*   **Step 3:** Inside `sink(r, c)`, return immediately if `(r, c)` is out of bounds or `grid[r][c] != '1'`.
*   **Step 4:** Mark `grid[r][c] = '0'` to avoid counting it again, and recursively call `sink` on all 4 neighboring cells.

**Example:**
*   **Input:** `[["1","1","0"],["1","0","0"],["0","0","1"]]`
*   **Output:** `2`

---

### 34. Kth Largest Element Using a Min-Heap
**The Problem:**
Given an unsorted list of integers `nums` and an integer `k`, find the `k`th largest element in the list without sorting the entire array.

**How to approach this (Prompt):**
*   **Step 1:** Import Python's `heapq` module and initialize an empty list `min_heap = []`.
*   **Step 2:** Loop through every number in `nums` and push it onto the heap using `heapq.heappush(min_heap, num)`.
*   **Step 3:** Whenever `len(min_heap) > k`, remove the smallest element using `heapq.heappop(min_heap)` so the heap only retains the `k` largest elements seen so far.
*   **Step 4:** After the loop ends, return `min_heap[0]` (the root of the min-heap).

**Example:**
*   **Input:** `nums = [3, 2, 1, 5, 6, 4]`, `k = 2`
*   **Output:** `5`

---

## Part 3: Advanced Challenges (35–50)

### 35. Longest Consecutive Sequence ($O(n)$ Time)
**The Problem:**
Given an unsorted list of integers, find the length of the longest sequence of consecutive elements without sorting the list.

**How to approach this (Prompt):**
*   **Step 1:** Convert `nums` into a `set` for $O(1)$ lookups.
*   **Step 2:** Loop through each `num` in the set.
*   **Step 3:** Check if `num - 1` is **not** in the set—this identifies `num` as the start of a new sequence.
*   **Step 4:** Use a `while` loop checking `current + 1 in num_set` to measure the streak length and track the global maximum.

**Example:**
*   **Input:** `[100, 4, 200, 1, 3, 2]`
*   **Output:** `4` *(Sequence: `[1, 2, 3, 4]`)*

---

### 36. Trapping Rain Water
**The Problem:**
Given a list of non-negative integers representing elevation bar heights of width `1`, compute how much rainwater can be trapped between the bars.

**How to approach this (Prompt):**
*   **Step 1:** Set pointers `left = 0`, `right = len(heights) - 1`, and variables `left_max = 0`, `right_max = 0`, `water = 0`.
*   **Step 2:** Loop `while left < right` and always process whichever side has the shorter bar.
*   **Step 3:** If `heights[left] < heights[right]`, update `left_max = max(left_max, heights[left])`, add `left_max - heights[left]` to `water`, and increment `left += 1`.
*   **Step 4:** Otherwise, perform the symmetric update on the `right` side and decrement `right -= 1`.

**Example:**
*   **Input:** `[0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]`
*   **Output:** `6`

---

### 37. Minimum Window Substring
**The Problem:**
Given two strings `s` and `t`, find the shortest contiguous substring in `s` that contains every character of `t` (including duplicates). Return `""` if none exists.

**How to approach this (Prompt):**
*   **Step 1:** Count required character frequencies of `t` in a dictionary `need` and set `required = len(need)`.
*   **Step 2:** Maintain a sliding window `[left, right]`, a `window` frequency dict, and `formed = 0`.
*   **Step 3:** Expand `right`, updating `window[s[right]]`. When `window[char] == need[char]`, increment `formed`.
*   **Step 4:** While `formed == required`, record the minimum window length, shrink from `left`, decrement `formed` if a required count drops below `need[char]`, and advance `left += 1`.

**Example:**
*   **Input:** `s = "ADOBECODEBANC"`, `t = "ABC"`
*   **Output:** `"BANC"`

---

### 38. Longest Increasing Subsequence (LIS)
**The Problem:**
Given an unsorted list of integers `nums`, return the length of the longest strictly increasing subsequence.

**How to approach this (Prompt):**
*   **Step 1:** Create `dp = [1] * len(nums)`.
*   **Step 2:** Loop `i` from `1` to `len(nums) - 1`.
*   **Step 3:** Inside it, loop `j` from `0` to `i - 1`.
*   **Step 4:** Whenever `nums[j] < nums[i]`, set `dp[i] = max(dp[i], dp[j] + 1)`. Return `max(dp)`.

**Example:**
*   **Input:** `[10, 9, 2, 5, 3, 7, 101, 18]`
*   **Output:** `4`

---

### 39. Word Ladder (Shortest Transformation Sequence)
**The Problem:**
Given `beginWord`, `endWord`, and `wordList`, find the length of the shortest transformation sequence changing one letter at a time such that every intermediate word is in `wordList`.

**How to approach this (Prompt):**
*   **Step 1:** Convert `wordList` to a `set`; return `0` if `endWord` is absent.
*   **Step 2:** Initialize a BFS `deque([(beginWord, 1)])` and a `visited = {beginWord}` set.
*   **Step 3:** Pop `(word, steps)` from the queue. If `word == endWord`, return `steps`.
*   **Step 4:** Try replacing each position in `word` with `'a'`–`'z'`. If the new word is in `wordSet` and not in `visited`, mark visited and enqueue `(new_word, steps + 1)`.

**Example:**
*   **Input:** `beginWord = "hit"`, `endWord = "cog"`, `wordList = ["hot", "dot", "dog", "lot", "log", "cog"]`
*   **Output:** `5`

---

### 40. Coin Change (Minimum Coins Needed)
**The Problem:**
Given coin denominations `coins` and a target `amount`, return the fewest number of coins needed to make `amount`, or `-1` if impossible.

**How to approach this (Prompt):**
*   **Step 1:** Initialize `dp = [float('inf')] * (amount + 1)` with `dp[0] = 0`.
*   **Step 2:** Loop `a` from `1` to `amount`.
*   **Step 3:** For each `coin` in `coins`, if `a - coin >= 0`, update `dp[a] = min(dp[a], dp[a - coin] + 1)`.
*   **Step 4:** Return `dp[amount]` if it is not infinity, else `-1`.

**Example:**
*   **Input:** `coins = [1, 2, 5]`, `amount = 11`
*   **Output:** `3`

---

### 41. Edit Distance (Levenshtein Distance)
**The Problem:**
Given two strings `word1` and `word2`, return the minimum number of insertions, deletions, or character replacements required to convert `word1` into `word2`.

**How to approach this (Prompt):**
*   **Step 1:** Create a 2D list `dp` of size `(m + 1) x (n + 1)`.
*   **Step 2:** Set base cases `dp[i][0] = i` and `dp[0][j] = j`.
*   **Step 3:** Loop `i` from `1..m` and `j` from `1..n`. If `word1[i - 1] == word2[j - 1]`, set `dp[i][j] = dp[i - 1][j - 1]`.
*   **Step 4:** Otherwise, set `dp[i][j] = 1 + min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])`. Return `dp[m][n]`.

**Example:**
*   **Input:** `word1 = "horse"`, `word2 = "ros"`
*   **Output:** `3`

---

### 42. Course Schedule (Cycle Detection via Topological Sort)
**The Problem:**
Given `numCourses` and prerequisite pairs `[course, prereq]`, determine if it is possible to finish all courses without hitting a circular dependency.

**How to approach this (Prompt):**
*   **Step 1:** Build an adjacency list mapping each `prereq` to dependent courses and an `in_degree` array counting prerequisites per course.
*   **Step 2:** Enqueue all courses with `in_degree == 0` into a `deque`, and set `completed = 0`.
*   **Step 3:** Pop a course, increment `completed`, and decrement `in_degree` for each unlocked neighbor.
*   **Step 4:** Push neighbors whose `in_degree` reaches `0`. Return `completed == numCourses`.

**Example:**
*   **Input:** `numCourses = 2`, `prerequisites = [[1, 0], [0, 1]]`
*   **Output:** `False`

---

### 43. Word Search in a 2D Grid
**The Problem:**
Given an `m x n` grid of letters and a `word`, return `True` if `word` can be traced sequentially through adjacent cells without reusing any cell.

**How to approach this (Prompt):**
*   **Step 1:** Loop over every cell `(r, c)` and call `dfs(r, c, 0)` whenever `board[r][c] == word[0]`.
*   **Step 2:** In `dfs(r, c, idx)`, return `True` if `idx == len(word)`; return `False` if out of bounds or `board[r][c] != word[idx]`.
*   **Step 3:** Save `temp = board[r][c]` and mark `board[r][c] = "#"` as visited.
*   **Step 4:** Recursively search all 4 directions with `idx + 1`, restore `board[r][c] = temp` afterward, and return whether any branch succeeded.

**Example:**
*   **Input:** `board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]]`, `word = "ABCCED"`
*   **Output:** `True`

---

### 44. LRU Cache Design
**The Problem:**
Design a Least Recently Used (LRU) Cache class supporting `get(key)` and `put(key, value)` operations, both running in $O(1)$ average time, evicting the least recently used item when capacity is exceeded.

**How to approach this (Prompt):**
*   **Step 1:** Use Python's `collections.OrderedDict` (or a doubly linked list + hash map) initialized with a fixed `capacity`.
*   **Step 2:** In `get(key)`, if `key` is not in the cache, return `-1`. Otherwise, call `cache.move_to_end(key)` to mark it as most recently used and return its value.
*   **Step 3:** In `put(key, value)`, if `key` already exists, update its value and call `cache.move_to_end(key)`.
*   **Step 4:** Otherwise, insert `cache[key] = value`, and if `len(cache) > capacity`, evict the oldest entry using `cache.popitem(last=False)`.

**Example:**
*   **Input:** Capacity `2` -> `put(1, 1)`, `put(2, 2)`, `get(1)` -> `1`, `put(3, 3)` (evicts key 2), `get(2)` -> `-1`

---

### 45. N-Queens Solver
**The Problem:**
Place `n` chess queens on an `n x n` chessboard so that no two queens attack each other (no shared row, column, or diagonal). Return all distinct board solutions.

**How to approach this (Prompt):**
*   **Step 1:** Track occupied columns (`cols`), positive diagonals (`r + c` in `pos_diag`), and negative diagonals (`r - c` in `neg_diag`) using three `set`s.
*   **Step 2:** Write a recursive function `backtrack(row)` placing one queen per row.
*   **Step 3:** Loop `col` from `0` to `n - 1`. Skip if `col`, `row + col`, or `row - col` is already in your sets.
*   **Step 4:** Place the queen, add coordinates to the three sets, recurse to `row + 1`, and remove them afterward (backtrack). Record the board when `row == n`.

**Example:**
*   **Input:** `n = 4`
*   **Output:** `[[".Q..", "...Q", "Q...", "..Q."], ["..Q.", "Q...", "...Q", ".Q.."]]`

---

### 46. Merge K Sorted Lists
**The Problem:**
Given `k` sorted lists of integers, merge all of them into a single sorted list efficiently in $O(N \log k)$ time.

**How to approach this (Prompt):**
*   **Step 1:** Initialize an empty `min_heap = []` and `result = []`.
*   **Step 2:** Push the first element of each non-empty list into `min_heap` as a tuple `(value, list_index, element_index)`.
*   **Step 3:** While `min_heap` is not empty, pop the smallest tuple `(val, l_idx, e_idx)` using `heapq.heappop` and append `val` to `result`.
*   **Step 4:** If `e_idx + 1 < len(lists[l_idx])`, push the next element `(lists[l_idx][e_idx + 1], l_idx, e_idx + 1)` into `min_heap`.

**Example:**
*   **Input:** `[[1, 4, 5], [1, 3, 4], [2, 6]]`
*   **Output:** `[1, 1, 2, 3, 4, 4, 5, 6]`

---

### 47. Sliding Window Maximum
**The Problem:**
Given a list of integers `nums` and a window size `k`, return a list containing the **maximum value** inside the sliding window as it moves one step at a time from left to right.

**How to approach this (Prompt):**
*   **Step 1:** Use a `collections.deque` (`dq`) to store **indices** of elements in monotonically decreasing order of their values.
*   **Step 2:** Loop `i` from `0` to `len(nums) - 1`. First, remove indices from the front (`dq.popleft()`) if they fall outside the window (`dq[0] <= i - k`).
*   **Step 3:** Remove indices from the back (`dq.pop()`) while `nums[dq[-1]] <= nums[i]`, since those smaller values can never be the maximum while `nums[i]` is in the window.
*   **Step 4:** Append `i` to `dq`, and once `i >= k - 1`, append `nums[dq[0]]` to your `result` list.

**Example:**
*   **Input:** `nums = [1, 3, -1, -3, 5, 3, 6, 7]`, `k = 3`
*   **Output:** `[3, 3, 5, 5, 6, 7]`

---

### 48. Dijkstra's Shortest Path Algorithm
**The Problem:**
Given a weighted directed graph with non-negative edge weights and a `start` node, find the shortest distance from `start` to every reachable node.

**How to approach this (Prompt):**
*   **Step 1:** Initialize a `distances` dictionary mapping every node to `float('inf')`, setting `distances[start] = 0`.
*   **Step 2:** Create a priority queue `pq = [(0, start)]` storing `(current_distance, node)` pairs.
*   **Step 3:** Pop `(dist, u)` using `heapq.heappop(pq)`. If `dist > distances[u]`, skip it as an outdated entry.
*   **Step 4:** For each `(neighbor, weight)` of `u`, if `dist + weight < distances[neighbor]`, update `distances[neighbor]` and push `(dist + weight, neighbor)` onto `pq`.

**Example:**
*   **Input:** `graph = {'A': [('B', 1), ('C', 4)], 'B': [('C', 2), ('D', 5)], 'C': [('D', 1)], 'D': []}`, `start = 'A'`
*   **Output:** `{'A': 0, 'B': 1, 'C': 3, 'D': 4}`

---

### 49. Serialize and Deserialize a Binary Tree
**The Problem:**
Design two functions: `serialize(root)` to convert a binary tree into a single string, and `deserialize(data)` to reconstruct the exact original binary tree from that string.

**How to approach this (Prompt):**
*   **Step 1:** In `serialize`, perform a **preorder DFS traversal** (`Root -> Left -> Right`), appending `str(node.val)` for real nodes and `"#"` for `None` children into a list, then join with `","`.
*   **Step 2:** In `deserialize`, split the string by `","` and wrap the list in an iterator (`tokens = iter(data.split(","))`).
*   **Step 3:** Write a recursive helper `build()`: call `val = next(tokens)`. If `val == "#"`, return `None`.
*   **Step 4:** Otherwise, create `node = TreeNode(int(val))`, recursively assign `node.left = build()` and `node.right = build()`, and return `node`.

**Example:**
*   **Input:** Binary tree `[1, 2, 3, None, None, 4, 5]`
*   **Output:** Serialized string `"1,2,#,#,3,4,#,#,5,#,#"` -> Deserialized back to identical tree.

---

### 50. Median of Two Sorted Arrays ($O(\log(\min(m, n)))$)
**The Problem:**
Given two sorted lists `nums1` and `nums2` of sizes `m` and `n`, find and return the **median** of the combined sorted elements in logarithmic time.

**How to approach this (Prompt):**
*   **Step 1:** Ensure `nums1` is the smaller array (swap them if `len(nums1) > len(nums2)`) so binary search runs on the shorter array.
*   **Step 2:** Set `low = 0`, `high = len(nums1)`, and `half = (len(nums1) + len(nums2) + 1) // 2`.
*   **Step 3:** Binary search for partition index `i = (low + high) // 2` in `nums1` and `j = half - i` in `nums2`. Grab the 4 border values (`left1, right1, left2, right2`), using `-inf` and `+inf` at boundaries.
*   **Step 4:** If `left1 <= right2 and left2 <= right1`, you found the valid partition—return `max(left1, left2)` for odd total length, or `(max(left1, left2) + min(right1, right2)) / 2` for even total length. Otherwise, adjust `high = i - 1` or `low = i + 1`.

**Example:**
*   **Input:** `nums1 = [1, 3]`, `nums2 = [2]`
*   **Output:** `2.0`
