# Leetcode Progress Tracker

**Milestones:** 15 by May 31 · 30 by Jun 30 · 50 by Jul 31 · 75 by Aug 31 · 105 by Sep 30
**Started:** 2026-05-01

---

## Weekly Progress
*(Mon–Sun weeks. Target: 3/week)*

| Week | Completed | Target | Status |
|------|-----------|--------|--------|
| 2026-12-28 – 2027-01-03 | 4 | 3 | ✅ done |
| 2026-12-21 – 2026-12-27 | 2 | 3 | ❌ missed |
| 2026-12-14 – 2026-12-20 | 4 | 3 | ✅ done |
| 2026-12-07 – 2026-12-13 | 2 | 3 | ❌ missed |
| 2026-11-30 – 2026-12-06 | 4 | 3 | ✅ done |
| 2026-08-31 – 2026-09-06 | 3 | 3 | ✅ done |
| 2026-08-24 – 2026-08-30 | 4 | 3 | ✅ done |
| 2026-08-17 – 2026-08-23 | 1 | 3 | ❌ missed |
| 2026-08-10 – 2026-08-16 | 4 | 3 | ✅ done |
| 2026-08-03 – 2026-08-09 | 2 | 3 | ❌ missed |
| 2026-07-27 – 2026-08-02 | 4 | 3 | ✅ done |
| 2026-07-20 – 2026-07-26 | 1 | 3 | ❌ missed |
| 2026-06-29 – 2026-07-05 | 1 | 3 | ⏳ in progress |
| 2026-06-16 – 2026-06-22 | 3 | 3 | ✅ done |
| 2026-06-09 – 2026-06-15 | 9 | 3 | ✅ done |
| 2026-06-02 – 2026-06-08 | 2 | 3 | ❌ missed |
| 2026-05-25 – 2026-05-31 | 3 | 3 | ✅ done |
| 2026-05-04 – 2026-05-10 | 8 | 3 | ✅ done |
| 2026-05-18 – 2026-05-24 | 4 | 3 | ✅ done |
| 2026-05-11 – 2026-05-17 | 5 | 3 | ✅ done |
| 2026-04-27 – 2026-05-03 | 2 | 3 | ❌ missed |

---

## Stats
- Total solved: 70
- Easy: 33 | Medium: 34 | Hard: 3
- Tracker active since: 2026-05-01

---

## Problem Log
*(sorted most recent first | Attempts = number of submissions before accepted)*

| Date | # | Title | Difficulty | Category | Attempts | Notes |
|------|---|-------|------------|----------|----------|-------|
| 2026-12-30 | 239 | Sliding Window Maximum | Hard | Sliding Window | 1 | Conf 3; needed help with the solution and failed to define the PriorityQueue comparator. Solved with a max-heap of (value, index) pairs: for each window, pop the top while its index is outside the window (lazy deletion), then the top is the max. O(n log n); the optimal O(n) uses a monotonic deque. |
| 2026-12-29 | 2529 | Maximum Count of Positive Integer and Negative Integer | Easy | Binary Search | 1 | Conf 5, independent. On a sorted array, the negatives count is the lower bound of 0 and the positives count is n minus the upper bound of 0; the answer is the larger of the two. Uses both bounds in one problem. |
| 2026-12-29 | 744 | Find Smallest Letter Greater Than Target | Easy | Binary Search | 1 | Conf 5, independent. Upper-bound search (first letter strictly greater than target), wrapping to `letters[0]` when none exists. Done on purpose to cement the upper bound after #34. |
| 2026-12-28 | 34 | Find First and Last Position of Element in Sorted Array | Medium | Binary Search | 1 | Conf 4 (almost 5). Two binary searches: lower bound (first index with value >= target) and upper bound (first index with value > target, minus 1 for the last position). First time deliberately using lower and upper bounds. Learned what binary search returns when the target is missing: the insertion position. |
| 2026-12-28 | 253 | Meeting Rooms II | Medium | Intervals | unknown | Repeat, conf 3 coach assessment; min-heap after guided oral review, List<Interval> comparator syntax assistance; user reports NeetCode accepted. |
| 2026-12-22 | 210 | Course Schedule II | Medium | Graphs | 1 | Conf 5, independent. Same prerequisite graph as #207, but return the order: Kahn's topological sort (in-degree queue) or DFS post-order, and return an empty array if a cycle blocks it. |
| 2026-12-21 | 134 | Gas Station | Medium | Greedy | 1 | Conf 3. Greedy single pass: track the running tank and the total surplus; when the tank drops below zero, the start can't be at or before this station, so restart from the next one. Same "reset on failure" thinking as #55 Jump Game. |
| 2026-12-17 | 55 | Jump Game | Medium | Greedy | many | Conf 2, **fail**. Found the solution very hard to understand even though the code is short; retry planned for 12-18. First Greedy problem (Nvidia list). |
| 2026-12-15 | 3264 | Final Array State After K Multiplication Operations I | Easy | Heap / Priority Queue | 1 | Conf 5, independent. Min-heap ordered by (value, index); k times pop the smallest, multiply it, push it back; write results into the array by index. |
| 2026-12-14 | 2558 | Take Gifts From the Richest Pile | Easy | Heap / Priority Queue | 1 | Conf 5, independent. Max-heap of pile sizes; k times, pop the largest and push back `floor(sqrt(pile))`; answer is the sum of what remains. |
| 2026-12-14 | 1046 | Last Stone Weight | Easy | Heap / Priority Queue | 1 | Conf 5, independent. Max-heap; while 2+ stones remain, pop the two heaviest and push back their difference if non-zero; answer is the last stone or 0. |
| 2026-12-08 | 394 | Decode String | Medium | Stack | 1 | Conf 3. Stack of (string so far, repeat count): push on `[`, on `]` pop and append the current segment repeated; build multi-digit counts with `k*10 + digit`. |
| 2026-12-07 | 92 | Reverse Linked List II | Medium | Linked List | 1 | Conf 3, "easy to forget". Dummy node, walk to the node just before `left`, reverse only the `left..right` segment, reconnect both ends. Extends #206 Reverse Linked List with the boundary rewiring of #1669. |
| 2026-11-30 | 57 | Insert Interval | Medium | Intervals | 1 | Conf 5, independent. Merge the new interval into the sorted non-overlapping list in three passes: copy intervals ending before the new one starts untouched, merge all intervals that overlap the new one into a single widened interval (min of starts, max of ends), then copy the remaining intervals that start after the new one ends. |
| 2026-11-30 | 739 | Daily Temperatures | Medium | Stack | 1 | Conf 5, independent. Monotonic decreasing stack of indices — for each day, pop while the stack's top index has a cooler temperature than today, and for each popped index the answer is `i - poppedIndex`; push today's index last. |
| 2026-12-02 | 994 | Rotting Oranges | Medium | Graphs | 1 | Conf 1, **fail**. Reached for DFS first (habit from flood-fill problems like Number of Islands), but rot spreads level-by-level from *all* initially rotten oranges simultaneously — that needs multi-source BFS, not DFS, to track the synchronized expansion correctly. Didn't land a working solution this session. |
| 2026-11-30 | 1011 | Capacity To Ship Packages Within D Days | Medium | Binary Search | 1 | Conf 4; mentor hints needed. Binary-search-on-the-answer, same shape as #875 Koko Eating Bananas — search the ship capacity over `[max(weights), sum(weights)]`, feasibility check = can the packages be split into ≤ D groups where each group's sum ≤ capacity (greedy accumulate-and-reset scan), minimize capacity. |
| 2026-09-05 | 207 | Course Schedule | Medium | Graphs | 1 | Conf 3; mentor-assisted. Model courses as a directed graph (prerequisite → course); the courses can all be finished iff the graph has no cycle — detect via DFS with a visiting/visited coloring (or Kahn's topological sort). |
| 2026-09-01 | 981 | Time Based Key-Value Store | Medium | Design | 1 | Conf 4; solved with ideas from mentor. HashMap<String, List<[timestamp,value]>> per key, appended in increasing timestamp order (set is always increasing); `get` binary-searches the key's list for the largest timestamp ≤ the query. Second Design entry. |
| 2026-08-31 | 199 | Binary Tree Right Side View | Medium | Trees | 1 | Conf 4; solved but the approach came with help from mentor. BFS level-order traversal — for each level, the last node visited (rightmost) is the one visible from the right side; collect one value per level. |
| 2026-08-28 | 167 | Two Sum II - Input Array Is Sorted | Easy | Two Pointers | 1 | Conf 5, independent. Sorted array lets two pointers converge deterministically: sum too small → move left right, sum too big → move right left, same navigation logic as #15 3Sum but without the dedup complexity. |
| 2026-08-26 | 252 | Meeting Rooms | Easy | Intervals | 1 | Conf 4; one hint from mentor, then solved on the first attempt. First time sorting a 2D array (`int[][]` intervals) — used a Comparator to sort by start time. Aha: once sorted by start, any conflict shows up as `intervals[i][0] < intervals[i-1][1]` (current start before previous end). |
| 2026-08-26 | 253 | Meeting Rooms II | Medium | Intervals | many | Conf 3; mentor-assisted. Explored 3 approaches before landing on the final one: (1) modeled Room objects each holding a list of Sessions, (2) brute-force increment across the full min–max value range, (3) edge-only scan tracking Math.max directly. Final (mentor-guided): TreeMap<time, delta> sweep — +1 at each meeting start, -1 at each end, walk the sorted keys accumulating a running sum, track res = Math.max(res, curSum). First exposure to TreeMap as an ordered sweep-line structure. First entry in the **Intervals** category. |
| 2026-08-24 | 498 | Diagonal Traverse | Medium | Matrix | 2 | Conf 2 fail on first attempt; needed both AI and mentor help. Same-day independent retry: conf 5. Direction-flip simulation — walk in the "up" direction (r--, c++) until hitting the right edge (then r++, flip direction) or the top edge (then c++, flip); walk in the "down" direction (r++, c--) until hitting the bottom edge (then c++, flip) or the left edge (then r++, flip). First entry in a newly added **Matrix** category. |
| 2026-08-18 | 752 | Open the Lock | Medium | Graphs | many | Conf 2 fail; needed both AI and mentor help, hard. BFS over the state graph — each 4-digit combo is a node, neighbors are the 8 combos reachable by turning one wheel ±1; shortest path from "0000" to target, skipping deadends, level = number of turns. |
| 2026-08-12 | 101 | Symmetric Tree | Easy | Trees | 2 | Conf 2 fail; needed ChatGPT help. Solved with BFS — queue pairs of nodes, compare each pair (both null OK, one null fails, val mismatch fails), enqueue (left.left, right.right) and (left.right, right.left) as the next pairs to check. |
| 2026-08-12 | 129 | Sum Root to Leaf Numbers | Medium | Trees | 1 | Conf 3, needed hints — pattern felt unusual (carrying an accumulated number down through recursion rather than just aggregating a value). DFS: pass `curr = curr*10 + node.val` down; at a leaf, add `curr` to a running total; internal nodes just recurse into children with the updated `curr`. |
| 2026-08-11 | 1669 | Merge In Between Linked Lists | Medium | Linked List | 1 | Conf 3; minor help from mentor. Find node at index a-1 and node at index b+1 by walking pointers, splice list2 in between: `nodeA.next = list2Head`, walk to list2's tail, `tail.next = nodeB`. |
| 2026-08-11 | 23 | Merge k Sorted Lists | Hard | Heap / Priority Queue | 2 | Conf 3; needed mentor help. Min-heap of size k holding the current head of each list; pop the smallest, append to result, push its `.next` if non-null; repeat until heap empty. O(n log k). |
| 2026-08-08 | 735 | Asteroid Collision | Medium | Stack | 1 | Conf 4, some hints needed. Monotonic stack: push right-movers; on a left-mover, pop-and-compare while top is a smaller right-mover (collision, smaller explodes), stop if top is a bigger right-mover (current explodes) or equal (both explode), push if stack empty or top is also a left-mover. |
| 2026-08-05 | 146 | LRU Cache | Medium | Design | many | Conf 2; needed mentor help. First Design-category problem — new bucket added to Pattern Targets/Category Coverage. Core structure: doubly linked list (O(1) add/remove at ends) + HashMap<key, node> for O(1) lookup; move-to-front on get/put, evict from the tail when over capacity. |
| 2026-07-29 | 875 | Koko Eating Bananas | Medium | Binary Search | many | Conf 2 fail; first exposure, needed a lot of help. Binary-search-on-the-answer pattern: search k (bananas/hr) over [1, max(piles)], feasibility check = sum(ceil(pile/k)) <= h, minimize k. Retried 07-30, still conf 2 — needed to check past solution. Two fails in a row; one more auto-parks. |
| 2026-07-29 | 415 | Add Strings | Easy | Math | many | Conf 2 fail originally, needed help from someone (first exposure). Retried independently 2 days later (07-31), conf 5. Digit-by-digit addition from the end with carry, building the result then reversing (or prepending). |
| 2026-07-29 | 695 | Max Area of Island | Medium | Graphs | 1 | Conf 5, independent, no hints. Near-identical to #200 Number of Islands (flood-fill DFS) — track max area instead of count. Bridge problem flagged back on 2026-05-31, finally done. |
| 2026-07-26 | 543 | Diameter of Binary Tree | Easy | Trees | many | Conf 2 fail originally; needed a lot of help. Retried independently 3 days later (07-29), conf 5. Aha: post-order DFS — at each node, diameter candidate = leftHeight + rightHeight, tracked via a separate max; return 1+max(left,right) height upward to the caller. |
| 2026-07-02 | 703 | Kth Largest Element in a Stream | Easy | Heap / Priority Queue | many | Conf 2 fail; first exposure to `PriorityQueue`. Mixed up `poll()`/`peek()`/`offer()` (Queue API) with `pop()`/`push()` (Deque API) — PriorityQueue only has the former. Core heap-size-k logic not yet confirmed solid. |
| 2026-06-20 | 338 | Counting Bits | Easy | Bit Manipulation | many | Conf 1 fail; spent several hours to understand. Canonical relation: `dp[i] = dp[i >> 1] + (i & 1)` — popcount(i) builds on popcount(i>>1) plus whether the lowest bit is set. |
| 2026-06-16 | 704 | Binary Search | Easy | Binary Search | 2 | Conf 4; minor bugs self-fixed. Base template: `while(l<=r)`, `mid=(l+r)/2`, move `l=mid+1` or `r=mid-1`, return mid if found / -1 if not. |
| 2026-06-16 | 876 | Middle of Linked List | Easy | Linked List | 1 | Conf 5, solved with HashSet (O(n) space). Note: fast/slow pointer (O(1) space) is the canonical approach — slow moves 1 step, fast moves 2; when fast hits end, slow is at middle. |
| 2026-06-15 | 35 | Search Insert Position | Easy | Binary Search | many | Conf 2 fail; needed to look at submission. Binary search template not yet internalized — fell back to linear scan (l++ one step at a time). Key missed insight: eliminate half the space each step with mid = (l+r)/2. |
| 2026-06-15 | 155 | Min Stack | Easy | Stack | many | Conf 3; needed AI help. O(1) getMin via auxiliary min-stack tracking the current minimum alongside each push. |
| 2026-06-12 | 133 | Clone Graph | Medium | Graphs | many | Conf 2 fail; needed video explanation. Core template: DFS/BFS + `map<original,clone>`; `map.put(node, curr)` must happen **before** recursing into neighbors — otherwise cycles cause infinite recursion. Retry tomorrow |
| 2026-06-12 | 268 | Missing Number | Easy | Bit Manipulation | 1 | Conf 5, independent. Second bit-manipulation problem same day — pattern building fast |
| 2026-06-12 | 191 | Number of 1 Bits | Easy | Bit Manipulation | 1 | Conf 3; first exposure to `&` and `>>>`. `n & 1` masks to the rightmost bit (only position where mask is 1), `n >>>= 1` shifts right filling with 0 (unsigned, unlike `>>` which sign-extends). Loop while n != 0, count when (n&1)==1 |
| 2026-06-11 | 217 | Contains Duplicate | Easy | Arrays & Hashing | 1 | Conf 5, independent. One-pass HashSet — `!set.add(num)` returns true on first repeat; caught own bug on the final return value (false, not true) by checking against the example output |
| 2026-06-11 | 15 | 3Sum | Medium | Two Pointers | many | Conf 2 fail; needed AI assistance — many bugs, classic dedup edge cases. Aha (pre-code, self-derived): sorted array → moving left pointer right increases sum, moving right pointer left decreases sum, so you can navigate to target=0 deterministically |
| 2026-06-11 | 346 | Moving Average from Data Stream | Easy | Sliding Window | 1 | Conf 4; first time using Queue interface — looked up poll()/remove() difference (special-value vs exception on empty); learned ArrayDeque is the default Queue/Deque impl over LinkedList (array-backed, no null elements, better cache locality) |
| 2026-06-09 | 98 | Validate Binary Search Tree | Medium | Trees | 3+ | Conf 3; painful, "easy to forget"; min/max bounds recursion — left subtree gets new max=node.val, right subtree gets new min=node.val; aha: violations can come from any ancestor, not just parent; use long bounds for Integer.MIN/MAX_VALUE edge cases |
| 2026-06-08 | 141 | Linked List Cycle | Easy | Linked List | 1 | Conf 5; HashSet<ListNode> of node references (not values — duplicates exist); while not null, check before add; fast return true or false |
| 2026-06-08 | 102 | Binary Tree Level Order Traversal | Medium | Trees | 1 | Grade 2 fail; overcomplicated with 2-node method signature; needed AI. Aha: dfs(node, level, map) — single node, pass node.left/right in recursion; LinkedHashMap preserves level order |
| 2026-05-31 | 200 | Number of Islands | Medium | Graphs | 1 | Conf 2 fail; watched + repeated. First Graph problem. Flood-fill: count = # of fresh sinks initiated; sink mutates grid (cell → '0') to prevent re-count; recursion guards = OOB + cell != '1' |
| 2026-05-27 | 5 | Longest Palindromic Substring | Medium | Dynamic Programming | 1 | Conf 3; needed implementation then bugs reproducing it — expand-around-center, check odd + even centers, track best (start,len) |
| 2026-05-27 | 235 | Lowest Common Ancestor of a Binary Search Tree | Easy | Trees | 1 | Conf 4; learned new BST trick — compare both vals to node, walk toward the split point (first node between p and q) |
| 2026-05-22 | 33 | Search in Rotated Sorted Array | Medium | Binary Search | 1 | Conf 3; slow on range-check step; edge case trap: return index not value |
| 2026-05-21 | 11 | Container With Most Water | Medium | Two Pointers | 1 | Two pointers clicked immediately; width = right−left, move shorter pointer inward |
| 2026-05-20 | 347 | Top K Frequent Elements | Medium | Arrays & Hashing | 1 | Freq map + stream sort by value desc + limit(k) + mapToInt + toArray |
| 2026-05-19 | 49 | Group Anagrams | Medium | Arrays & Hashing | 1 | Solution needed; sorted char key → HashMap<String,List<String>>; computeIfAbsent; return new ArrayList<>(map.values()) |
| 2026-05-17 | 21 | Merge Two Sorted Lists | Easy | Linked List | 1 | Solution needed; iterative dummy node approach; while both != null, pick smaller, attach remainder |
| 2026-05-12 | 572 | Subtree of Another Tree | Easy | Trees | 1 | Solution needed; reuses isSameTree; base cases: subRoot==null→true, root==null→false |
| 2026-05-11 | 100 | Same Tree | Easy | Trees | 1 | Conf 2 fail; close but looked up; pattern: null checks first, then val, then recurse |
| 2026-05-11 | 104 | Maximum Depth of Binary Tree | Easy | Trees | 1 | Recursion still new; aha: 1 + Math.max(left, right) |
| 2026-05-10 | 226 | Invert Binary Tree | Easy | Trees | 1 | First tree problem; recursion new concept; solution needed |
| 2026-05-08 | 206 | Reverse Linked List | Easy | Linked List | 1 | First linked list problem; save next before redirecting |
| 2026-05-05 | 153 | Find Minimum in Rotated Sorted Array | Medium | Binary Search | 3+ | Solution needed; first binary search problem |
| 2026-05-05 | 20 | Valid Parentheses | Easy | Stack | 1 | First stack problem; new pattern |
| 2026-05-04 | 128 | Longest Consecutive Sequence | Hard | Arrays & Hashing | 2 | |
| 2026-05-04 | 3 | Longest Substring Without Repeating Characters | Medium | Sliding Window | 4 | 4 attempts across May 1–4 |
| 2026-05-04 | 242 | Valid Anagram | Easy | Arrays & Hashing | 2 | |
| 2026-05-04 | 125 | Valid Palindrome | Easy | Two Pointers | 1 | |
| 2026-05-03 | 121 | Best Time to Buy and Sell Stock | Easy | Sliding Window | 2 | 2 attempts across Apr 30 and May 3 |
| 2026-05-01 | 1 | Two Sum | Easy | Arrays & Hashing | 4 | Hash map approach |

---

## Spaced Repetition Queue
*(SM-2 algorithm — see CLAUDE.md. Sort: ascending Next Review.)*

| # | Title | Last Review | Reps | EF | Interval (d) | Next Review | Fails | Skips |
|---|-------|-------------|------|------|--------------|-------------|-------|-------|
| 543 | Diameter of Binary Tree | 2026-08-21 | 1 | 1.92 | 3 | 2026-08-24 | 0 | 0 |
| 735 | Asteroid Collision | 2026-08-21 | 1 | 2.60 | 3 | 2026-08-24 | 0 | 0 |
| 875 | Koko Eating Bananas | 2026-08-21 | 1 | 1.96 | 3 | 2026-08-24 | 0 | 0 |
| 498 | Diagonal Traverse | 2026-08-24 | 1 | 2.28 | 3 | 2026-08-27 | 0 | 0 |
| 1669 | Merge In Between Linked Lists | 2026-08-24 | 1 | 2.46 | 3 | 2026-08-27 | 0 | 0 |
| 346 | Moving Average from Data Stream | 2026-07-10 | 4 | 2.80 | 49 | 2026-08-28 | 0 | 0 |
| 252 | Meeting Rooms | 2026-08-26 | 1 | 2.50 | 3 | 2026-08-29 | 0 | 0 |
| 141 | Linked List Cycle | 2026-07-08 | 4 | 2.90 | 53 | 2026-08-30 | 0 | 0 |
| 167 | Two Sum II - Input Array Is Sorted | 2026-08-28 | 1 | 2.60 | 3 | 2026-08-31 | 0 | 0 |
| 217 | Contains Duplicate | 2026-07-10 | 4 | 2.90 | 53 | 2026-09-01 | 0 | 0 |
| 268 | Missing Number | 2026-07-14 | 4 | 2.90 | 53 | 2026-09-05 | 0 | 0 |
| 572 | Subtree of Another Tree | 2026-07-08 | 5 | 2.24 | 62 | 2026-09-08 | 0 | 0 |
| 704 | Binary Search | 2026-07-20 | 4 | 2.80 | 51 | 2026-09-09 | 0 | 0 |
| 199 | Binary Tree Right Side View | 2026-09-09 | 1 | 2.60 | 3 | 2026-09-12 | 0 | 0 |
| 981 | Time Based Key-Value Store | 2026-09-09 | 1 | 2.60 | 3 | 2026-09-12 | 0 | 0 |
| 121 | Best Time to Buy and Sell Stock | 2026-09-11 | 1 | 2.16 | 3 | 2026-09-14 | 0 | 0 |
| 415 | Add Strings | 2026-09-11 | 1 | 2.28 | 3 | 2026-09-14 | 0 | 0 |
| 155 | Min Stack | 2026-09-11 | 1 | 2.20 | 3 | 2026-09-14 | 0 | 0 |
| 876 | Middle of Linked List | 2026-07-20 | 4 | 2.90 | 56 | 2026-09-14 | 0 | 0 |
| 752 | Open the Lock | 2026-09-09 | 2 | 2.04 | 7 | 2026-09-16 | 0 | 0 |
| 3 | Longest Substring Without Repeating Characters | 2026-08-11 | 5 | 2.12 | 51 | 2026-10-01 | 0 | 0 |
| 104 | Maximum Depth of Binary Tree | 2026-07-15 | 5 | 2.52 | 90 | 2026-10-13 | 0 | 0 |
| 98 | Validate Binary Search Tree | 2026-07-10 | 5 | 2.56 | 98 | 2026-10-16 | 0 | 0 |
| 128 | Longest Consecutive Sequence | 2026-07-20 | 5 | 2.42 | 90 | 2026-10-18 | 0 | 0 |
| 5 | Longest Palindromic Substring | 2026-08-17 | 5 | 2.24 | 68 | 2026-10-24 | 0 | 0 |
| 206 | Reverse Linked List | 2026-07-23 | 5 | 2.56 | 103 | 2026-11-03 | 0 | 0 |
| 100 | Same Tree | 2026-07-23 | 5 | 2.68 | 108 | 2026-11-08 | 0 | 0 |
| 191 | Number of 1 Bits | 2026-09-11 | 4 | 2.12 | 59 | 2026-11-09 | 0 | 0 |
| 21 | Merge Two Sorted Lists | 2026-08-12 | 5 | 2.58 | 104 | 2026-11-24 | 0 | 0 |
| 153 | Find Minimum in Rotated Sorted Array | 2026-07-10 | 6 | 2.34 | 143 | 2026-11-30 | 0 | 0 |
| 101 | Symmetric Tree | 2026-11-30 | 1 | 2.14 | 3 | 2026-12-03 | 0 | 0 |
| 1011 | Capacity To Ship Packages Within D Days | 2026-11-30 | 1 | 2.50 | 3 | 2026-12-03 | 0 | 0 |
| 23 | Merge k Sorted Lists | 2026-11-30 | 1 | 2.46 | 3 | 2026-12-03 | 0 | 0 |
| 129 | Sum Root to Leaf Numbers | 2026-11-30 | 1 | 2.46 | 3 | 2026-12-03 | 0 | 0 |
| 739 | Daily Temperatures | 2026-11-30 | 1 | 2.60 | 3 | 2026-12-03 | 0 | 0 |
| 57 | Insert Interval | 2026-11-30 | 1 | 2.60 | 3 | 2026-12-03 | 0 | 0 |
| 695 | Max Area of Island | 2026-12-03 | 1 | 2.90 | 3 | 2026-12-06 | 0 | 0 |
| 994 | Rotting Oranges | 2026-12-03 | 1 | 1.96 | 3 | 2026-12-06 | 0 | 0 |
| 235 | Lowest Common Ancestor of a BST | 2026-09-15 | 4 | 2.36 | 80 | 2026-12-04 | 0 | 0 |
| 92 | Reverse Linked List II | 2026-12-15 | 1 | 2.36 | 3 | 2026-12-18 | 0 | 0 |
| 394 | Decode String | 2026-12-08 | 2 | 2.36 | 3 | 2026-12-11 | 0 | 0 |
| 1046 | Last Stone Weight | 2026-12-14 | 1 | 2.60 | 3 | 2026-12-17 | 0 | 0 |
| 2558 | Take Gifts From the Richest Pile | 2026-12-14 | 1 | 2.60 | 3 | 2026-12-17 | 0 | 0 |
| 3264 | Final Array State After K Multiplication Operations I | 2026-12-15 | 1 | 2.60 | 3 | 2026-12-18 | 0 | 0 |
| 703 | Kth Largest Element in a Stream | 2026-12-15 | 1 | 1.94 | 3 | 2026-12-18 | 0 | 0 |
| 55 | Jump Game | 2026-12-18 | 1 | 2.18 | 3 | 2026-12-21 | 0 | 0 |
| 134 | Gas Station | 2026-12-21 | 1 | 2.36 | 3 | 2026-12-24 | 0 | 0 |
| 207 | Course Schedule | 2026-12-22 | 1 | 2.22 | 3 | 2026-12-25 | 0 | 0 |
| 210 | Course Schedule II | 2026-12-22 | 1 | 2.60 | 3 | 2026-12-25 | 0 | 0 |
| 34 | Find First and Last Position of Element in Sorted Array | 2026-12-28 | 1 | 2.50 | 3 | 2026-12-31 | 0 | 0 |
| 744 | Find Smallest Letter Greater Than Target | 2026-12-29 | 1 | 2.60 | 3 | 2027-01-01 | 0 | 0 |
| 2529 | Maximum Count of Positive Integer and Negative Integer | 2026-12-29 | 1 | 2.60 | 3 | 2027-01-01 | 0 | 0 |
| 146 | LRU Cache | 2026-12-29 | 1 | 2.14 | 3 | 2027-01-01 | 0 | 0 |
| 239 | Sliding Window Maximum | 2026-12-31 | 2 | 2.46 | 7 | 2027-01-07 | 0 | 0 |
| 49 | Group Anagrams | 2026-09-11 | 5 | 2.68 | 108 | 2026-12-28 | 0 | 0 |
| 242 | Valid Anagram | 2026-08-11 | 5 | 2.90 | 140 | 2026-12-29 | 0 | 0 |
| 125 | Valid Palindrome | 2026-08-12 | 5 | 2.90 | 140 | 2026-12-30 | 0 | 0 |
| 253 | Meeting Rooms II | 2026-12-28 | 1 | 2.22 | 3 | 2026-12-31 | 0 | 0 |
| 11 | Container With Most Water | 2026-08-21 | 5 | 3.00 | 174 | 2027-02-11 | 0 | 0 |
| 133 | Clone Graph | 2026-11-30 | 3 | 2.44 | 80 | 2027-02-18 | 0 | 0 |
| 338 | Counting Bits | 2026-11-30 | 4 | 2.46 | 80 | 2027-02-18 | 0 | 0 |
| 15 | 3Sum | 2026-11-30 | 3 | 2.48 | 81 | 2027-02-19 | 0 | 0 |
| 226 | Invert Binary Tree | 2026-11-30 | 4 | 2.56 | 93 | 2027-03-03 | 0 | 0 |
| 102 | Binary Tree Level Order Traversal | 2026-11-30 | 4 | 2.58 | 94 | 2027-03-04 | 0 | 0 |
| 347 | Top K Frequent Elements | 2026-12-14 | 3 | 2.64 | 99 | 2027-03-23 | 0 | 0 |
| 20 | Valid Parentheses | 2026-08-21 | 6 | 2.64 | 261 | 2027-05-09 | 0 | 0 |
| 33 | Search in Rotated Sorted Array | 2026-08-21 | 6 | 2.76 | 298 | 2027-06-15 | 0 | 0 |
| 35 | Search Insert Position | 2026-12-29 | 5 | 2.68 | 255 | 2027-09-10 | 0 | 0 |
| 1 | Two Sum | 2026-08-21 | 6 | 3.00 | 420 | 2027-10-15 | 0 | 0 |
| 200 | Number of Islands | 2026-12-02 | 7 | 2.34 | 400 | 2028-01-06 | 0 | 0 |

---

## Parked Problems
*(Pulled from SR rotation after 3 consecutive fails or manually. Retry after completing bridge problems.)*

| # | Title | Pattern | Parked On | Reason | Bridge Problems |
|---|-------|---------|-----------|--------|-----------------|
| 1971 | Find if Path Exists in Graph | Graphs | 2026-06-15 | Solution approach (Union-Find/DSU) felt too complex on first exposure — a new data structure layered on top of graph basics. Never reached the SR queue. | #997 Find the Town Judge (Easy — adjacency/degree counting, simpler graph input parsing); #841 Keys and Rooms (Medium — DFS reachability, same shape as #1971 but solvable with the BFS/DFS+visited-set toolkit from #133 Clone Graph, no Union-Find needed) |

---

## Retired Problems
*(Removed from active rotation by user choice — outgrown, duplicate, or personally disliked. Problem Log entries remain as history. No further reviews scheduled.)*

| # | Title | Pattern | Retired On | Reason |
|---|-------|---------|------------|--------|

*(none currently)*

---

## Pattern Targets
*(Target counts loosely aligned with NeetCode 150. Gap = Target − Solved. Prioritize patterns with high Gap and stale Last New.)*

| Pattern | Target | Solved | Gap | Last New | Days Stale | Priority |
|---------|--------|--------|-----|----------|------------|----------|
| Arrays & Hashing | 10 | 6 | **4** | 2026-06-11 | 0 | 🔥 urgent |
| Two Pointers | 5 | 4 | **1** | 2026-08-28 | 0 | 🔥 urgent |
| Sliding Window | 6 | 4 | **2** | 2026-12-30 | 0 | 🔥 urgent |
| Stack | 7 | 5 | **2** | 2026-12-08 | 0 | 🔥 urgent |
| Binary Search | 7 | 9 | **-2** | 2026-12-29 | 0 | 🔥 urgent |
| Linked List | 10 | 6 | **4** | 2026-12-07 | 0 | 🔥 urgent |
| Trees | 12 | 11 | **1** | 2026-08-31 | 0 | 🔥 urgent |
| Tries | 3 | 0 | **3** | never | — | 🔥 urgent |
| Heap / Priority Queue | 7 | 5 | **2** | 2026-12-15 | 0 | 🔥 urgent |
| Backtracking | 8 | 0 | **8** | never | — | 🔥 urgent |
| Graphs | 10 | 7 | **3** | 2026-12-22 | 0 | 🔥 urgent |
| Dynamic Programming | 12 | 1 | **11** | 2026-05-27 | 0 | ⬇️ low (deprioritized) |
| Greedy | 8 | 2 | **6** | 2026-12-21 | 0 | 🔥 urgent |
| Intervals | 5 | 3 | **2** | 2026-11-30 | 0 | 🔥 urgent |
| Bit Manipulation | 5 | 3 | **2** | 2026-06-20 | 0 | ⬇️ low (deprioritized) |
| Math | 3 | 1 | **2** | 2026-07-29 | 0 | 🔥 urgent |
| Design | 3 | 2 | **1** | 2026-09-01 | 0 | 🔥 urgent |
| Matrix | 4 | 1 | **3** | 2026-08-24 | 0 | 🔥 urgent |

---

## Category Coverage

| Category | Problems Solved | Coverage Notes |
|----------|----------------|----------------|
| Arrays & Hashing | 6 | Two Sum ✓, Valid Anagram ✓, Longest Consecutive Sequence ✓, Group Anagrams ✓, Top K Frequent Elements ✓, Contains Duplicate ✓ |
| Two Pointers | 4 | Valid Palindrome ✓, Container With Most Water ✓, 3Sum ✓, Two Sum II - Input Array Is Sorted ✓ |
| Sliding Window | 4 | Best Time to Buy and Sell Stock ✓, Longest Substring Without Repeating Characters ✓, Moving Average from Data Stream ✓, Sliding Window Maximum ✓ (max-heap with lazy deletion, conf 3 then conf 5; also solved with the O(n) monotonic deque) |
| Stack | 5 | Valid Parentheses ✓, Min Stack ✓, Asteroid Collision ✓ (monotonic stack), Daily Temperatures ✓ (monotonic decreasing stack of indices), Decode String ✓ (stack for nested repeats) |
| Binary Search | 9 | Find Minimum in Rotated Sorted Array ✓, Search in Rotated Sorted Array ✓, Search Insert Position ✓, Binary Search ✓, Koko Eating Bananas ✓ (binary-search-on-answer), Capacity To Ship Packages Within D Days ✓ (binary-search-on-answer, same shape as Koko), Find First and Last Position ✓ (lower and upper bound), Find Smallest Letter Greater Than Target ✓ (upper bound, wrap-around), Maximum Count of Positive and Negative Integer ✓ (both bounds around 0) |
| Linked List | 6 | Reverse Linked List ✓, Merge Two Sorted Lists ✓, Linked List Cycle ✓, Middle of Linked List ✓, Merge In Between Linked Lists ✓, Reverse Linked List II ✓ (partial reversal, flagged easy to forget) |
| Trees | 11 | Invert Binary Tree ✓, Maximum Depth of Binary Tree ✓, Same Tree ✓, Subtree of Another Tree ✓, Lowest Common Ancestor of a BST ✓, Binary Tree Level Order Traversal ✓, Validate Binary Search Tree ✓, Diameter of Binary Tree ✓, Sum Root to Leaf Numbers ✓, Symmetric Tree ✓, Binary Tree Right Side View ✓ |
| Tries | 0 | Not started |
| Heap / Priority Queue | 5 | Kth Largest Element in a Stream ✓ (first heap problem, PriorityQueue Queue-vs-Deque API confusion), Merge k Sorted Lists ✓, Last Stone Weight ✓ (max-heap, pop two and push difference), Take Gifts From the Richest Pile ✓ (max-heap, pop and push sqrt), Final Array State After K Multiplication Operations I ✓ (min-heap by value then index) |
| Backtracking | 0 | Not started |
| Graphs | 7 | Number of Islands ✓ (flood-fill DFS), Clone Graph ✓, Max Area of Island ✓, Open the Lock ✓ (BFS on state graph), Course Schedule ✓ (cycle detection via DFS coloring / topological sort), Rotting Oranges ✗ (conf 1 fail — reached for DFS, needed multi-source BFS instead), Course Schedule II ✓ (topological order, conf 5) |
| Dynamic Programming | 1 | Longest Palindromic Substring ✓ (expand-around-center) |
| Greedy | 2 | Jump Game ✓ (conf 2 fail on 12-17, conf 4 on the 12-18 retry; first greedy problem), Gas Station ✓ (conf 3, single-pass greedy with reset) |
| Intervals | 3 | Meeting Rooms ✓ (sort by start time, check consecutive pairs for overlap — first 2D-array sort via Comparator), Meeting Rooms II ✓ (sweep-line via TreeMap: +1 at start time, -1 at end time, running sum = concurrent meetings, max running sum = rooms needed), Insert Interval ✓ (three-pass merge: before / overlapping-merge / after) |
| Bit Manipulation | 3 | Number of 1 Bits ✓, Missing Number ✓, Counting Bits ✓ |
| Math | 1 | Add Strings ✓ (digit-by-digit addition with carry) |
| Design | 2 | LRU Cache ✓ (needed mentor help; doubly linked list + hashmap), Time Based Key-Value Store ✓ (hashmap of lists + binary search on timestamp) |
| Matrix | 1 | Diagonal Traverse ✓ (direction-flip simulation with boundary checks) |

---

## Weak Spots Summary
*(use this to prioritize new problems — fills in as you go)*

- #415 Add Strings (conf 2 fail → conf 5 → conf 4) — new specific trap on the 09-11 review, 39 days late (decay Reps 1→0): forgot to flush the leftover carry after the digit loop ends — if `carry==1` once both strings are exhausted, it must be prepended to the result. Core digit-by-digit + carry mechanics otherwise solid. Reps 0→1, EF 2.28 (flat), Interval→3, next 2026-09-14 — worth confirming the carry-flush trap doesn't resurface.
- #703 Kth Largest Element in a Stream (conf 2 fail → conf 2 fail → conf 4 → conf 5 → conf 2 fail → conf 5) — missed the 08-06 tight retry by a day, but the 08-07 retry landed clean. Fails cleared 1→0, Reps 0→1, EF 1.64→1.74, Interval→3, next 2026-08-10. Looks like the 08-05 fail was a long-gap forgetting effect, not a genuine regression — 08-10 confirms either way.
- #133 Clone Graph (conf 2 fail → conf 5 → conf 3 → conf 5 → conf 5) — two consecutive conf 5s post-dip, the up-and-down history looks resolved. Reps 4, Interval jumps to 34d, next 2026-08-13.
- #347 Top K Frequent Elements (conf 2 fail → conf 5 → conf 5 → conf 5 → conf 5) — 18 days late (lateness decay dropped pre-grade Reps 3→2), then a clean pass anyway. Stream sort mechanics held up despite the long gap. Reps 2→3, EF 2.54, Interval jumps to 39d, next 2026-09-19.
- #200 Number of Islands — conf 4 pass on 06-26 (Reps 3→4, Interval 16→34). Bounds bug persisting at that point: forgot `grid.length-1` again in the OOB guard — same family as prior reviews. Conf 5 on 07-29 (a day early), Reps 4→5, EF 2.14→2.24, Interval 34→73, next 2026-10-10 — first clean pass with no reported friction, bounds trap looks resolved.
- #5 Longest Palindromic Substring (conf 3 → conf 2 fail → conf 4 → conf 4 → conf 4 → conf 5) — first clean conf 5, 16 days late with no decay triggered. The `(len-1)/2` even-length off-by-one formula finally surfaced without a nudge. Reps 4→5, EF 2.14→2.24, Interval jumps to 68d, next 2026-10-24.
- #235 Lowest Common Ancestor of BST (conf 2 fail → conf 5 → conf 5 → conf 5 → conf 5) — fourth consecutive conf 5. BST split-point insight (compare both p.val/q.val to node.val, walk toward the side where they agree) fully consolidated. Reps 4, Interval jumps to 34d, next 2026-08-10.
- #100 Same Tree — clicked on retry (conf 5); null checks first, then val, then recurse. Conf 5 again on 07-23 review, Reps 4→5, Interval jumps to 108d, next 2026-11-08 — fully consolidated.
- #49 Group Anagrams — clicked on retry (conf 5); sorted char key + computeIfAbsent pattern locked in
- #21 Merge Two Sorted Lists — clicked on retry (conf 5); dummy node pattern locked in. Conf 5 again on 08-12, Reps 4→5, Interval jumps to 104d, next 2026-11-24 — fully consolidated.
- #572 Subtree of Another Tree (conf 4) — recurring trap: returned isSameTree instead of isSubtree in recursive call; had to check past submission
- #155 Min Stack (conf 3 → conf 5 → conf 3 borderline → conf 2 fail → conf 5) — clean recovery on the tight retry. Fails cleared 1→0, Reps 0→1, EF 2.00→2.10, Interval→3, next 2026-08-07. The auxiliary min-stack idea came back fine once revisited — 08-07 is the real test of whether this sticks or slides again.
- #141 Linked List Cycle (conf 5 ×3) — three clean reviews, but all three used Set-based detection (recursion+set this time, iterative+set before that), never the canonical fast/slow two-pointer (Floyd's). Same gap as #876 Middle of Linked List — comfortable with the O(n)-space workaround, hasn't drilled the O(1) two-pointer technique on either problem yet.
- #876 Middle of Linked List — four reviews, four O(n)-space approaches: HashSet (solve), unknown (2nd review), ArrayList (3rd review 06-26), HashMap (4th review 07-20, 4 days late). Fast/slow pointer still never attempted despite three separate flags. This is no longer a one-off gap — it's a consistent avoidance pattern. **Recommend a dedicated bridge rep before the next scheduled review (2026-09-14): re-solve #876 same-day using only fast/slow, no map/set/list allowed, to force the O(1) technique before the long interval makes it easy to skip again.**
- #20 Valid Parentheses — cleared on retry (conf 5); trap was two loops; one loop + closing→opening map is the pattern. Conf 4 on 07-29 (Reps 4→5, EF flat 2.54, Interval 39→99, next 2026-11-05): new specific trap — pushed to the stack in the wrong spot within the loop (mechanics right, sequencing off). Worth double-checking push-before-check-vs-after ordering next review.
- #15 3Sum (conf 2 fail → conf 4 → conf 4 → conf 5 → conf 5) — four clean reviews in a row, two straight conf 5s. The while-vs-if duplicate-skip bug appears fully resolved. Reps 4, Interval jumps to 34d, next 2026-08-13.
- #102 Binary Tree Level Order Traversal (conf 2 fail → conf 4 → conf 5 → conf 5) — third conf 5 in a row. `dfs(node, level, map)` signature + LinkedHashMap pattern fully consolidated. Reps 4, Interval jumps to 38d, next 2026-08-14.
- #191 Number of 1 Bits (conf 3 → conf 2 fail → conf 2 fail → conf 5 → conf 5 → conf 5 → conf 5 → conf 4) — first slip since the streak of four straight conf 5s. 33 days late (decay Reps 4→3), conf 4: momentarily forgot the exact `n & 1` (get last bit) / `n >>>= 1` (shift right) mechanics, recovered before finishing. Not a fail, but the "fully locked in" call from the streak looks slightly premature — worth watching at the next review. Reps 3→4, EF 2.12 (flat), Interval 28→59, next 2026-11-09.
- #35 Search Insert Position (conf 2 fail → conf 4 → conf 5 → conf 5 → conf 5) — three consecutive conf 5s (06-19, 06-26, 07-14). Binary search template (`mid=(l+r)/2`, eliminate half each step, `left` is the insert position when loop exits) fully consolidated — the forgetting-fast worry flagged after the original fail is resolved. Reps 3→4, Interval jumps to 40d, next 2026-08-23.
- #226 Invert Binary Tree (conf 5 ×4 straight) — recursion fully locked in, no typos this round either. Reps 4, Interval jumps to 38d, next 2026-08-14.
- #98 Validate Binary Search Tree (conf 3 → conf 4 → conf 4 → conf 5 → conf 5) — two consecutive conf 5s (07-09, 07-10), first time the Integer→Long bounds trick surfaced without deliberate effort, confirmed twice in a row. Reps 5, Interval jumps to 98d, next 2026-10-16.
- #338 Counting Bits (conf 1 fail → conf 5 → conf 5 → conf 5 → conf 5) — fourth conf 5 in a row. `dp[i] = dp[i>>1] + (i&1)` fully consolidated despite the rough conf-1 start. Reps 4, EF 2.36, Interval jumps to 34d, next 2026-08-23.
- #33 Search in Rotated Sorted Array (conf 3 → conf 4) — aha immediate: find sorted half first. Two traps: use `l < r` not `l != r`; use `l = mid + 1` not `l = mid` (infinite loop otherwise). HashSet workaround for -1 case is unnecessary — just `return -1` after the while loop exits.
- #153 Find Minimum in Rotated Sorted Array (conf 4 stable → conf 5 → conf 5) — two consecutive conf 5s (07-09, 07-10). Recurring trap historically: `mid = left + (right - left) / 2` not `mid = left`. Reps 6, Interval jumps to 143d, next 2026-11-30 — very long horizon now, worth a sanity check whether the trap resurfaces at that gap.
- #128 Longest Consecutive Sequence — two traps: iterate mySet not nums (duplicates → O(n²)), guard checks start not end of sequence
- #121 Best Time to Buy and Sell Stock (conf 3×2 → conf 4 → conf 2 fail → conf 5 → conf 5, decayed → conf 5, decayed again) — this problem keeps passing clean every time it's actually attempted, but keeps slipping past its short interval before that happens: 07-20 review was 5 days late (decay, Reps 1→0), 07-30 review was 7 days late against a 3-day interval (`ratio≈3.33`, decay again Reps 1→0). Two consecutive decayed-but-passing reviews — the trick itself is not the problem, the review cadence is. Trap: `r++` must be outside the if/else. One-pass aha: if prices[r] < prices[l], found cheaper buy → move l; else compute profit. r always advances.
- #3 Longest Substring Without Repeating Characters (conf 2 fail → conf 4 → conf 5 → conf 5 → conf 5 → conf 5) — fifth consecutive pass, fourth straight conf 5. Sliding window + hashmap bookkeeping fully consolidated. Reps 4→5, Interval jumps to 51d, next 2026-10-01, EF 2.12.

---

- #875 Koko Eating Bananas (conf 2 fail → conf 2 fail → conf 5) — saved right at the park threshold. Binary-search-on-the-answer (search the feasibility space over k, not the array) finally clicked independently on the third attempt. Fails cleared 2→0, Reps 0→1, EF 1.86→1.96, Interval→3, next 2026-08-07 — that review is the real retention test given how rocky the first two attempts were.
- #146 LRU Cache (conf 2 fail → conf 3, needed ChatGPT help) — still not independent after two attempts same day. Two specific bugs on the second try: (1) forgot to link head↔tail in the constructor; (2) in `put`'s eviction branch, called `map.remove(tail.prev.key)` *after* already unlinking `tail.prev`, so the key was already gone — fix is to remove from the map before unlinking the node (read-then-delete, never delete-then-read the same reference). Fails cleared 1→0, Reps 0→1, EF 2.18→2.04, Interval→3, next 2026-08-08 — that review needs to be independent, no outside help, to actually trust the pattern.
- #543 Diameter of Binary Tree (conf 2 fail → conf 5 → conf 2 fail → conf 5) — clean recovery on the tight retry the very next day. Fails cleared 1→0, Reps 0→1, EF 1.96→2.06, Interval→3, next 2026-08-17. Re-deriving the leftHeight+rightHeight-as-candidate insight (rather than trying to recall it) held up.

- #11 Container With Most Water — conf 5, reviewed 2 days early. Reps 4→5, EF 2.90→3.00, Interval 58→174, next 2027-02-11. Fully consolidated, very long horizon now.
- #20 Valid Parentheses — conf 5, reviewed far ahead of schedule (76 days early). Reps 5→6, EF 2.54→2.64, Interval 99→261, next 2027-05-09. Still clean at this distance.
- #33 Search in Rotated Sorted Array — conf 5, reviewed far ahead of schedule (98 days early). Reps 5→6, EF 2.66→2.76, Interval 108→298, next 2027-06-15. Still clean.
- #200 Number of Islands — conf 5, reviewed 50 days early. Reps 5→6, EF 2.24→2.34, Interval 73→171, next 2027-02-08. Still clean.
- #200 Number of Islands — conf 4, solved via BFS for the first time (every prior solve used DFS flood-fill). First attempt happened to be the same session as a Rotting Oranges attempt that needed BFS and failed — switching traversal styles on a problem already deeply consolidated under DFS is a good sign of real flexibility, not rote memorization. Reps 6→7, EF 2.34 (flat), Interval 171→400, next 2028-01-06 — very long horizon now.
- #23 Merge k Sorted Lists — conf 4, 7 days late (lateness decay dropped pre-grade Reps 1→0). Reps 0→1, EF 2.36 (flat), Interval→3, next 2026-08-24.
- #129 Sum Root to Leaf Numbers — conf 4, 6 days late (decay Reps 1→0). Reps 0→1, EF 2.36 (flat), Interval→3, next 2026-08-24.
- #146 LRU Cache — conf 4, 13 days late (decay Reps 1→0). Reps 0→1, EF 2.04 (flat), Interval→3, next 2026-08-24. Previously flagged "still not independent" after two mentor-assisted attempts — this pass didn't report needing help, worth confirming at the 08-24 retry whether that holds.
- #543 Diameter of Binary Tree — conf 3 (borderline pass), 4 days late (decay Reps 1→0). Reps 0→1, EF 2.06→1.92 (dropped), Interval→3, next 2026-08-24. This problem has a forget-then-recover history (fail → conf5 → fail → conf5). New specific trap this round: struggled writing the depth/height helper without an `int` accumulator param — tried to thread a running count through the signature instead of trusting the return value; needed mentor help to recognize that "depth of a node" here means the recursive height contribution (`1 + max(leftHeight, rightHeight)`) computed on the way back up, not something passed down. Same conceptual family as the post-order height pattern from #104/#98 — worth connecting explicitly at the 08-24 retry.
- #695 Max Area of Island — conf 5, 5 days late (decay Reps 1→0). Reps 0→1, EF 2.70→2.80, Interval→3, next 2026-08-24.
- #735 Asteroid Collision — conf 5, 10 days late (decay Reps 1→0). Reps 0→1, EF 2.50→2.60, Interval→3, next 2026-08-24.
- #875 Koko Eating Bananas — conf 4, 14 days late (decay Reps 1→0). Reps 0→1, EF 1.96 (flat), Interval→3, next 2026-08-24. Encouraging — no fail despite the long gap, given the rocky two-fail original history.
- #1 Two Sum — conf 5, reviewed 117 days early. Reps 5→6, EF 2.90→3.00, Interval 140→420, next 2027-10-15. Sixth clean pass, no fails ever — very long horizon now.
- #347 Top K Frequent Elements — conf 5, 86 days late (decay Reps 3→2). Reps 2→3, EF 2.54→2.64, Interval→99, next 2027-03-23. Stream sort mechanics held up across a long gap.
- Java comparators for PriorityQueue (conf 3 on #239 Sliding Window Maximum, 2026-12-30; also needed comparator-syntax help on #253 Meeting Rooms II on 12-28): defining `(a, b) -> ...` for pairs and tie-breaks is a repeated stumbling block, not a one-off. Drill with #692 Top K Frequent Words (frequency desc, then alphabetical) and #973 K Closest Points. Update 12-31: #239 re-solved at conf 5 with the heap and then with the O(n) monotonic deque; comparator practice (#692, #973) still pending.

## Requested Problems
*(Problems from interviews or specific areas to practice — prioritize these in upcoming sessions)*

| # | Title | Source | Date Added | Status |
|---|-------|--------|------------|--------|

---

## Session Notes

**2026-12-31**
- #239 Sliding Window Maximum: conf 5, 2 days early (no decay). Solved with the max-heap again, then also with the O(n) monotonic deque (the canonical solution, same "pop while worse" idea as #739). Reps 1→2, EF 2.36→2.46, Interval 3→7, next 2027-01-07. Unique solved count unchanged (70).

**2026-12-30**
- #239 Sliding Window Maximum: **new problem** (Sliding Window 3→4, Gap 3→2; first Hard since #23). Conf 3, needed help with the solution and failed at defining the comparator for the max-heap (user wants more comparator practice). Max-heap of (value, index) with lazy deletion of out-of-window indices. Attempts inferred as 1. New SR entry: Reps 0→1, EF 2.50→2.36, Interval→3, next 2027-01-02. Week of 12-28 now 4/3.

**2026-12-29 (cont. 3)**
- #146 LRU Cache: conf 4, 26 days late against a 3-day interval (`lateness_ratio≈9.7`, decay 3 — Reps 1→0). Reps 0→1, EF 2.14 (flat), Interval→3, next 2027-01-01. Nvidia-list problem; its history was shaky (conf 2 fail, mentor-assisted, then conf 4 and conf 5 passes), so a short interval is right.

**2026-12-29 (cont. 2)**
- #2529 Maximum Count of Positive Integer and Negative Integer: **new problem** (Binary Search 8→9, Gap -1→-2). Conf 5, independent. Third bound drill in a row after #34 and #744: negatives = lower bound of 0, positives = n minus the upper bound of 0. New SR entry: Reps 0→1, EF 2.60, Interval→3, next 2027-01-01. Week of 12-28 hit 3/3.

**2026-12-29 (cont.)**
- #744 Find Smallest Letter Greater Than Target: **new problem** (Binary Search 7→8, past target, Gap 0→-1). Conf 5, independent, chosen on purpose to cement the upper bound after #34. The upper-bound search (first element strictly greater) plus wrap-around to index 0 when the search runs off the end. New SR entry: Reps 0→1, EF 2.60, Interval→3, next 2027-01-01.

**2026-12-29**
- #35 Search Insert Position: conf 5, reviewed 70 days early (no decay), done on purpose to cement the lower-bound idea after #34. Reps 4→5, EF 2.58→2.68, Interval 99→255, next 2027-09-10. `left` at loop exit is the lower bound (first index with value >= target), the same fact #34 relies on.

**2026-12-28**
- 6-day gap since 2026-12-22 (normal session). Week of 12-21 closed at 2/3 (missed). Many SR items are overdue (#394 since 12-11).
- Nvidia list check: of the 16 "most common in the last 6 months" problems, 5 are unsolved: #34 (done now), #93, #239, #42, #158. Planned order: #34, #93, #239, #42, #158.
- #34 Find First and Last Position: **new problem** (Binary Search 6→7, Gap 1→0, target reached). Conf 4, almost 5. First time using lower and upper bounds: previously only used the plain lower-bound-style search, and never knew what binary search returns when the target is absent (the insertion position, same as #35 Search Insert Position). Two bound searches: first index with value >= target, first index with value > target. New SR entry: Reps 0→1, EF 2.50, Interval→3, next 2026-12-31.
**2026-12-28 — Voice review**
- #253 and #252: oral confidence 2/5 each, guided recall, no code tested. Heap complexity drill: revisit fixed vs variable k, peek vs offer/poll, min-heap for largest k. Next independent check recommended 2026-12-29. See [voice_sessions.md](voice_sessions.md). At oral stage, coding SM-2 and solved counts unchanged.
- Later same session #253: user reports NeetCode tests passed after coding with Java comparator assistance and prior guided algorithm recall. Coach grade 3 (assisted borderline pass), lateness decay Reps 1→0 then 0→1, EF 2.36→2.22, next 2026-12-31. Independent oral retry still recommended Dec 29. Unique solved count unchanged.


**2026-12-22 (cont.)**
- #210 Course Schedule II: **new problem** (Graphs 6→7, Gap 4→3). Conf 5, independent, the same day as the #207 review, so the topological-sort idea transferred directly. New SR entry: Reps 0→1, EF 2.50→2.60, Interval→3, next 2026-12-25.

**2026-12-22**
- #207 Course Schedule: conf 4, 97 days late against a 7-day interval (`lateness_ratio≈14.9`, decay 3 — Reps 2→0). Reps 0→1, EF 2.22 (flat), Interval→3, next 2026-12-25. Up from conf 3 on the last two passes.

**2026-12-21**
- #134 Gas Station: **new problem** (Greedy 1→2, Gap 7→6). Conf 3, reason not yet given. New SR entry: Reps 0→1, EF 2.50→2.36, Interval→3, next 2026-12-24. Second Greedy problem in a week, same family as #55.

**2026-12-18**
- #55 Jump Game: conf 4 on the tight retry, on time (no decay). **Fails cleared 1→0.** Reps 0→1, EF 2.18 (flat), Interval→3, next 2026-12-21.

**2026-12-17 (cont.)**
- #55 Jump Game: **new problem** (Greedy 0→1, Gap 8→7, first Greedy entry). Conf 2 fail: the idea behind the short solution was hard to understand. Fails 0→1, Reps 0, EF 2.50→2.18, Interval→1, tight retry 2026-12-18 (user plans to work on it tomorrow). One more fail leaves Fails=2, so a third parks it.
- Context: part of the Nvidia-list push (see memory). Recommended next new problem was #238 Product of Array Except Self.

**2026-12-17**
- #347 Top K Frequent Elements: re-solved 3 days after the 12-14 review, this time with a bucket array (index = frequency, O(n) time) instead of the earlier stream sort (O(n log n)). No confidence given and the problem was not due, so SR state is unchanged (Reps 3, EF 2.64, next 2027-03-23).

**2026-12-15 (cont. 2)**
- #92 Reverse Linked List II: conf 4 (up from conf 3 on the first solve), 5 days late against a 3-day interval (`lateness_ratio≈2.67`, decay 1 — Reps 1→0). Reps 0→1, EF 2.36 (flat), Interval→3, next 2026-12-18.

**2026-12-15 (cont.)**
- #703 Kth Largest Element in a Stream: conf 5, 88 days late against a 3-day interval (`lateness_ratio≈30`, decay 4, Reps already 1→0). Reps 0→1, EF 1.84→1.94, Interval→3, next 2026-12-18. Clean pass on a problem with a fail history (PriorityQueue API confusion) after a long gap; four heap problems in the last two days likely helped.

**2026-12-15**
- #3264 Final Array State After K Multiplication Operations I: **new problem** (Heap / Priority Queue 4→5, Gap 3→2). Conf 5, independent. Min-heap with an index tie-break. New SR entry: Reps 0→1, EF 2.60, Interval→3, next 2026-12-18. Week of 12-14 hit 3/3.

**2026-12-14**
- 6-day gap since 2026-12-08 (normal session). #92 (due 12-10) and #394 (due 12-11) are now overdue in the SR queue.
- #1046 Last Stone Weight and #2558 Take Gifts From the Richest Pile: **new problems** (Heap / Priority Queue 2→4, Gap 5→3). Both conf 5, independent: max-heap, pop the largest, push back the transformed value. New SR entries: Reps 0→1, EF 2.60, Interval→3, next 2026-12-17 each.
- #347 Top K Frequent Elements: conf 5, 86 days late against a 39-day interval (`lateness_ratio≈3.2`, decay 1 — Reps 3→2). Reps 2→3, EF 2.54→2.64, Interval→99, next 2027-03-23.

**2026-12-08 (cont.)**
- #394 Decode String: same-day second pass right after a mentor session, conf 4, faster. Reps 1→2, EF 2.36 (flat). User wants to repeat in a few days, so Interval kept at 3 (not SM-2's 7), next 2026-12-11.

**2026-12-08**
- #394 Decode String: **new problem** (Stack 4→5, Gap 3→2). Conf 3. Each `[` saves the outer context on a stack and each `]` restores it. New SR entry: Reps 0→1, EF 2.50→2.36, Interval→3, next 2026-12-11.

**2026-12-07**
- #92 Reverse Linked List II: **new problem** (Linked List 5→6, Gap 5→4). Conf 3, flagged "easy to forget". The key is holding on to the node before `left` and the segment's original head (which becomes its tail) so both ends can be reconnected. New SR entry: Reps 0→1, EF 2.50→2.36, Interval→3, next 2026-12-10.

**2026-12-03 (cont.)**
- #994 Rotting Oranges: conf 4, tight retry on time (no decay). **Fails cleared 1→0** — multi-source BFS landed this time. Reps 0→1, EF 1.96 (flat), Interval→3, next 2026-12-06. Clean recovery one day after the DFS-habit fail.

**2026-12-03**
- #695 Max Area of Island: conf 5, 101 days late against a 3-day interval (`lateness_ratio≈34.67`, decay 5 — Reps already 0). Reps 0→1, EF 2.80→2.90, Interval→3, next 2026-12-06. Solved via BFS instead of the original DFS flood-fill — second grid problem in two days (after #200 Number of Islands on 12-02) switched to BFS cleanly, confirming the earlier DFS-only habit is breaking.

**2026-12-02 (cont.)**
- #994 Rotting Oranges: **new problem, fail** (Graphs 5→6, Gap 5→4). Conf 1. Reached for DFS first out of habit (the Number of Islands flood-fill template), but rot spreads level-by-level from *all* initially rotten oranges at once — that's multi-source BFS (seed the queue with every rotten cell, track minutes as BFS levels), not DFS. Didn't land a working solution. Tight retry tomorrow 2026-12-03 (Interval=1, Fails=1) — one more fail parks it.

**2026-12-02**
- #200 Number of Islands: conf 4, reviewed well ahead of schedule (next review wasn't due until 2027-02-08, so no decay applied). Solved via BFS for the first time ever — all six prior passes used the DFS flood-fill template. Reps 6→7, EF 2.34 (flat), Interval 171→400, next 2028-01-06.
- Session also included an attempt at Rotting Oranges (not yet logged — reached for DFS first, realized it needs multi-source BFS, didn't land it independently). Pending confidence to file it.

**2026-11-30 (cont.)**
- #1011 Capacity To Ship Packages Within D Days: **new problem** (Binary Search 5→6, Gap 2→1). Conf 4, mentor hints needed. Explicitly recognized as the same binary-search-on-the-answer shape as #875 Koko Eating Bananas — search the capacity over `[max(weights), sum(weights)]`, feasibility = can it ship within D days at that capacity (greedy accumulate-and-reset), minimize capacity. Pattern transfer from Koko noticed independently before coding.

**2026-11-30**
- 76-day gap since the last session (2026-09-15) — well past the 30-day warm-up-sprint threshold, but this session opened with a direct batch-log request rather than a review sprint, so logged as given.
- Batch of 10 confidence-only re-solves (conf 5 each, lateness decay applied per SM-2): #15 3Sum (Reps 2→3, Interval→81, next 2027-02-19), #133 Clone Graph (Reps 2→3, Interval→80, next 2027-02-18), #226 Invert Binary Tree (Reps 3→4, Interval→93, next 2027-03-03), #102 Binary Tree Level Order Traversal (Reps 3→4, Interval→94, next 2027-03-04), #101 Symmetric Tree (Reps 0→1, Interval→3, next 2026-12-03), #35 Search Insert Position (Reps 3→4, Interval→99, next 2027-03-09), #338 Counting Bits (Reps 3→4, Interval→80, next 2027-02-18), #23 Merge k Sorted Lists (Reps 0→1, Interval→3, next 2026-12-03), #129 Sum Root to Leaf Numbers (Reps 0→1, Interval→3, next 2026-12-03), #146 LRU Cache (Reps 0→1, Interval→3, next 2026-12-03). All clean passes despite the long gap — no regressions.
- #739 Daily Temperatures: **new problem** (Stack 3→4, Gap 4→3). Conf 5, independent. Monotonic decreasing stack of indices — pop while the top is cooler than today, answer for each popped index is `i - poppedIndex`, push today last.
- #57 Insert Interval: **new problem** (Intervals 2→3, Gap 3→2). Conf 5, independent. Three-pass merge: copy intervals ending before the new one, merge all overlapping intervals into one widened interval, copy intervals starting after it ends.

**2026-09-15 (cont.)**
- #235 Lowest Common Ancestor of a BST: conf 4 (approach-only recall), 36 days late against a 34-day interval (`lateness_ratio≈2.06`, decay 1 — Reps 4→3). Reps 3→4, EF 2.36 (flat), Interval 34→80, next 2026-12-04.

**2026-09-15**
- #703 Kth Largest Element in a Stream: conf 5, 36 days late against a 3-day interval (`lateness_ratio≈13`, decay 3 — Reps 1→0). Reps 0→1, EF 1.74→1.84, Interval→3, next 2026-09-18. Another clean pass on a problem with genuine fail history — heap-size-k logic and PriorityQueue API holding up.

**2026-09-11 (cont. 4)**
- #191 Number of 1 Bits: conf 4, 33 days late against a 28-day interval (`lateness_ratio≈2.18`, decay 1 — Reps 4→3). Momentarily forgot the exact bit-masking mechanics (`n & 1` to read the last bit, `n >>>= 1` to shift right) — first slip since a streak of four straight conf-5s had this flagged as "fully locked in." Reps 3→4, EF 2.12 (flat), Interval 28→59, next 2026-11-09.

**2026-09-11 (cont. 3)**
- #155 Min Stack: conf 5 (approach-only recall), 35 days late against a 3-day interval (`lateness_ratio≈12.67`, decay 3 — Reps 1→0). Reps 0→1, EF 2.10→2.20, Interval→3, next 2026-09-14. This one has a wobbly history (conf3→conf5→conf3 borderline→conf2 fail→conf5) — another clean pass is a good sign, but it's still only Reps=1 post-decay, so treat as fragile until a couple more clean reviews land.

**2026-09-11 (cont. 2)**
- #49 Group Anagrams: conf 5 (approach-only recall), 37 days late against a 42-day interval (`lateness_ratio≈1.88`, no decay). Reps 4→5, EF 2.58→2.68, Interval 42→108, next 2026-12-28. Very long horizon now — fully consolidated.

**2026-09-11 (cont.)**
- #415 Add Strings: conf 4, 39 days late against a 3-day interval (`lateness_ratio=14`, decay 3 — Reps 1→0). Reps 0→1, EF 2.28 (flat), Interval→3, next 2026-09-14. New specific trap: forgot to flush the leftover carry after the digit loop ends — if `carry==1` once both strings are exhausted, it needs to be prepended to the result; mechanics of the digit-by-digit addition itself were fine.

**2026-09-11**
- #121 Best Time to Buy and Sell Stock: conf 5 (approach-only recall), 40 days late against a 3-day interval (`lateness_ratio≈14.33`, decay 3 — Reps 1→0). Reps 0→1, EF 2.06→2.16, Interval→3, next 2026-09-14. Same recurring pattern as before — the one-pass trick itself never fails when attempted, the review cadence is what keeps slipping (this is at least the third time this problem decays before being reviewed).

**2026-09-09 (cont. 4)**
- #752 Open the Lock: same-day second pass, conf 4 (up from conf 3 earlier today). Reps 1→2, EF 2.04 (flat), Interval→7, next 2026-09-16. Second consecutive pass in one day — good sign the recovery from the earlier fail streak is real, not a fluke.

**2026-09-09 (cont. 3)**
- #752 Open the Lock: conf 3 (borderline pass, approach-only recall), 21 days late against a 1-day interval (`lateness_ratio=22`, decay 4 — Reps was already 0, no further drop). **Fails cleared 1→0 — pulled back from park risk** (one more fail would have parked it). Reps 0→1, EF 2.18→2.04, Interval→3, next 2026-09-12 — tight retry, real test of whether the BFS state-graph approach actually stuck or this was a close call.

**2026-09-09 (cont. 2)**
- #981 Time Based Key-Value Store: conf 5 (approach-only recall), 5 days late (lateness decay dropped pre-grade Reps 1→0). Reps 0→1, EF 2.50→2.60, Interval→3, next 2026-09-12. HashMap-of-lists + binary search on timestamp held up clean.

**2026-09-09 (cont.)**
- #207 Course Schedule: conf 3 (borderline pass, approach-only recall), 1 day late (no decay, ratio≈1.33). Reps 1→2, EF 2.36→2.22, Interval→7, next 2026-09-16.

**2026-09-09**
- #199 Binary Tree Right Side View: conf 5, 6 days late against a 3-day interval (lateness decay dropped pre-grade Reps 1→0). Reps 0→1, EF 2.50→2.60, Interval→3, next 2026-09-12. BFS level-order (last node per level) held up clean despite the gap.

**2026-09-05**
- #207 Course Schedule: **new problem** (Graphs 4→5, Gap 6→5). Conf 3, mentor-assisted. Modeled courses as a directed graph, detected whether the prerequisite graph has a cycle (DFS coloring / topological sort) — if it does, not all courses can be finished. New SR entry: Reps 0→1, EF 2.50→2.36, Interval→3, next 2026-09-08.

**2026-09-01**
- #981 Time Based Key-Value Store: **new problem** (Design 1→2, Gap 2→1). Conf 4, solved with ideas from mentor. HashMap<String, List<[timestamp,value]>> per key (list stays timestamp-increasing since sets are always increasing); `get` binary-searches the key's list for the largest timestamp ≤ the query, falling back to "" if none. New SR entry: Reps 0→1, EF 2.50, Interval→3, next 2026-09-04.

**2026-08-31**
- #199 Binary Tree Right Side View: **new problem** (Trees 10→11, Gap 2→1). Conf 4, approach came with mentor help. BFS level-order — the last node visited at each level is the rightmost (visible) one; collect one value per level. New SR entry: Reps 0→1, EF 2.50, Interval→3, next 2026-09-03.

**2026-08-28**
- #167 Two Sum II - Input Array Is Sorted: **new problem** (Two Pointers 3→4, Gap 2→1). Conf 5, independent. Sorted-array two pointers converge deterministically toward the target — same navigational logic as #15 3Sum, without the dedup complexity. New SR entry: Reps 0→1, EF 2.60, Interval→3, next 2026-08-31.

**2026-08-26**
- #252 Meeting Rooms: **new problem** — second entry in **Intervals** category (Solved 1→2, Gap 4→3). Conf 4, one hint from mentor, solved on the first attempt after that. First time sorting a 2D array (`int[][]`) — used a Comparator to sort by start time; once sorted, a conflict is `intervals[i][0] < intervals[i-1][1]`. New SR entry: Reps 0→1, EF 2.50 (flat), Interval→3, next 2026-08-29.
- #253 Meeting Rooms II: **new problem** — first entry in **Intervals** category (Target 5, Solved 0→1, Gap 5→4). Conf 3, mentor-assisted. Explored three self-derived approaches first — a Room/Session object model, a brute-force range-increment scan, and an edges-only Math.max scan — before the mentor guided to the final TreeMap sweep-line solution: map each start to +1 and each end to -1, walk the sorted keys accumulating a running sum, track the max running sum as the answer. First time using TreeMap as an ordered sweep-line structure (rather than a hash map). New SR entry: Reps 0→1, EF 2.50→2.36, Interval→3, next 2026-08-29.

**2026-08-24 (cont.)**
- #1669 Merge In Between Linked Lists: conf 5, 10 days late (lateness decay dropped pre-grade Reps 1→0). Reps 0→1, EF 2.36→2.46, Interval→3, next 2026-08-27. Splice mechanics (find a-1 and b+1, relink through list2) held up clean despite the gap.

**2026-08-24**
- #498 Diagonal Traverse: **new problem** — first entry in a newly added **Matrix** category (Target 4, Solved 0→1, Gap 4→3). Conf 2 fail on first attempt, needed both AI and mentor help. Same-day independent retry: conf 5. Aha: direction-flip simulation — walk "up" (r--, c++) until the right edge (then r++, flip) or top edge (then c++, flip); walk "down" (r++, c--) until the bottom edge (then c++, flip) or left edge (then r++, flip). Same fail→independent-retry shape as #146 LRU Cache. New SR entry: Fails 1→0, Reps 0→1, EF 2.50→2.18→2.28, Interval→3, next 2026-08-27.

**2026-08-21**
- Batch backlog review: 11 confidence-only reviews (approaches recalled/verified, no fresh code run) against the SR queue.
- #752-adjacent backlog cleared: #23 Merge k Sorted Lists (conf4, 7d late, decay Reps1→0, next 08-24), #129 Sum Root to Leaf Numbers (conf4, 6d late, decay, next 08-24), #146 LRU Cache (conf4, 13d late, decay, next 08-24 — previously flagged "not independent," this pass reported no help needed), #543 Diameter of Binary Tree (conf3 borderline, 4d late, decay, EF dropped 2.06→1.92, next 08-24 — watch closely given its forget/recover history), #695 Max Area of Island (conf5, 5d late, decay, next 08-24), #735 Asteroid Collision (conf5, 10d late, decay, next 08-24), #875 Koko Eating Bananas (conf4, 14d late, decay, next 08-24 — encouraging given rocky original history).
- Five long-horizon reviews done early/far-early, all conf5 and clean: #11 Container With Most Water (next 2027-02-11), #20 Valid Parentheses (next 2027-05-09), #33 Search in Rotated Sorted Array (next 2027-06-15), #200 Number of Islands (next 2027-02-08), #1 Two Sum (117 days early, next 2027-10-15).
- 7 of the 12 now converge on a single retry date, 2026-08-24 — good natural checkpoint for the tight-retry crop, especially #543.
- #543 follow-up detail: the conf-3 friction was a specific trap, not general fuzziness — tried to write the depth/height helper with an `int` accumulator param instead of trusting the return value; needed mentor help to see that "depth" here is the post-order height contribution (`1 + max(leftHeight, rightHeight)`), same family as #104/#98's height pattern.

**2026-08-18**
- #752 Open the Lock: **new problem** (Graphs 3→4, Gap 7→6). Conf 2 fail, hard, needed both AI and mentor help. BFS over the state graph — each 4-digit combo is a node, neighbors are the 8 combos reachable by turning one wheel ±1, shortest path from "0000" to target while skipping deadends, level = number of turns. New SR entry: Fails 0→1, Reps 0, EF 2.50→2.18, Interval→1, tight retry tomorrow 2026-08-19.

**2026-08-17**
- #5 Longest Palindromic Substring: conf 5, Reps 4→5, EF 2.14→2.24, Interval 32→68, next 2026-10-24. First clean conf 5 — the even-length off-by-one formula finally surfaced without a nudge.

**2026-08-14**
- #101 Symmetric Tree: conf 3, Fails cleared (1→0). 1 day late (lateness decay had already zeroed pre-grade Reps, no change). Forgot to wrap `(left, right)` node pairs for the queue at first, but self-recovered — BFS-with-queue structure and comparison conditions came back correctly. Reps 0→1, EF 2.18→2.04, Interval→3, next 2026-08-17.
- #543 Diameter of Binary Tree: conf 5, Fails cleared (1→0). Reps 0→1, EF 1.96→2.06, Interval→3, next 2026-08-17. Clean recovery on the tight retry — same next-review date as #101, both post-fail retention checks land together.

**2026-08-13**
- #543 Diameter of Binary Tree: conf 2, **fail** (12 days late; lateness decay dropped pre-grade Reps 1→0, then the fail reset EF too). Completely forgot the approach — had to re-derive it by repeating Maximum Depth (#104) first. Fails 0→1, Reps→0, EF 2.28→1.96, Interval→1, next 2026-08-14. First real regression since the original fail.
- #695 Max Area of Island: conf 5, 12 days late (lateness decay dropped pre-grade Reps 1→0). Reps 0→1, EF 2.60→2.70, Interval→3, next 2026-08-16. Held up clean despite the long gap — flood-fill-with-max-tracking pattern surviving well.

**2026-08-12**
- #125 Valid Palindrome: conf 5, Reps 4→5, EF 2.80→2.90, Interval 50→140, next 2026-12-30. Very long horizon now — fully consolidated, no fails ever recorded.
- #129 Sum Root to Leaf Numbers: **new problem** (Trees 8→9, Gap 4→3). Conf 3, 1 attempt, needed hints — pattern felt unusual (carrying an accumulated running number down through recursion, rather than aggregating a value on the way back up). Aha: pass `curr = curr*10 + node.val` down the call; at a leaf, add `curr` to a running total. New SR entry: Reps 0→1, EF 2.36, next 2026-08-15.
- #101 Symmetric Tree: **new problem** (Trees 9→10, Gap 3→2). Conf 2 fail, 2 attempts, needed ChatGPT help. Solved with BFS — queue pairs of nodes, compare each pair (both null OK, one null fails, val mismatch fails), enqueue (left.left,right.right) and (left.right,right.left) as the next pairs. New SR entry: Fails 0→1, Reps 0, EF 2.50→2.18, Interval→1, tight retry tomorrow 2026-08-13.
- #21 Merge Two Sorted Lists: conf 5, Reps 4→5, EF 2.48→2.58, Interval 42→104, next 2026-11-24. Fully consolidated, long horizon now.

**2026-08-11 (cont.)**
- #33 Search in Rotated Sorted Array: conf 5, Reps 4→5, EF 2.56→2.66, Interval 42→108, next 2026-11-27. Very long horizon now — fully consolidated.
- #1669 Merge In Between Linked Lists: **new problem** (Linked List 4→5, Gap 6→5). Conf 3, 1 attempt, minor mentor help. Find node at index a-1 and node at index b+1, splice: `nodeA.next = list2Head`, walk to list2's tail, `tail.next = nodeB`. New SR entry: Reps 0→1, EF 2.36, next 2026-08-14.
- #347 Top K Frequent Elements: conf 5, 18 days late (lateness decay dropped pre-grade Reps 3→2). Reps 2→3, EF 2.44→2.54, Interval→39, next 2026-09-19. Held up clean despite the long gap.
- #3 Longest Substring Without Repeating Characters: conf 5, Reps 4→5, EF 2.02→2.12, Interval 25→51, next 2026-10-01. Fourth straight conf 5 — fully consolidated.
- #242 Valid Anagram: conf 5, Reps 4→5, EF 2.80→2.90, Interval 50→140, next 2026-12-29. Very long horizon now — fully consolidated, no fails ever recorded.
- #125 Valid Palindrome: conf 5, Reps 4→5, EF 2.80→2.90, Interval 50→140, next 2026-12-30. Very long horizon now — fully consolidated, no fails ever recorded.

**2026-08-11**
- #23 Merge k Sorted Lists: **new problem** (Heap/Priority Queue 1→2, Gap 6→5). Conf 3, 2 attempts, needed mentor help. Min-heap of size k holding each list's current head; pop smallest, append to result, push its `.next` if non-null; repeat until heap empty — O(n log k). New SR entry: Reps 0→1, EF 2.50→2.36, next 2026-08-14.

**2026-08-08**
- #735 Asteroid Collision: **new problem** (Stack 2→3, Gap 5→4). Conf 4, 1 attempt, some hints needed. First monotonic-stack problem — push right-movers, on a left-mover pop-and-compare against smaller right-movers (they explode), stop on a bigger right-mover (current explodes) or equal (both explode), push if stack empty or top is also a left-mover. New SR entry: Reps 0→1, EF 2.50, next 2026-08-11.

**2026-08-07**
- #703 Kth Largest Element in a Stream: conf 5, Fails cleared (1→0). Reps 0→1, EF 1.64→1.74, Interval→3, next 2026-08-10. Bounced back clean after missing the tight retry by a day — the 08-05 fail looks like a long-gap effect rather than a real regression.

**2026-08-05**
- #146 LRU Cache: **new problem** — first entry in a newly added **Design** category (Target 3, Solved 0→1, Gap 3→2). Conf 2, needed mentor help. Core structure: doubly linked list (O(1) add/remove at both ends) + HashMap<key,node> for O(1) lookup, move-to-front on get/put, evict from the tail on overflow. SR entry: Fails 0→1, Reps 0, EF 2.50→2.18, Interval→1, tight retry tomorrow 2026-08-06.
- #146 LRU Cache: same-day retry, conf 3 (needed ChatGPT help again). Two bugs: missing head↔tail link in constructor; evicted from the map after already unlinking the tail node instead of before. Fails cleared, Reps 0→1, EF 2.18→2.04, Interval→3, next 2026-08-08.
- #703 Kth Largest Element in a Stream: conf 2, **fail** (17 days late; lateness decay dropped pre-grade Reps 2→1, then the fail reset it fully). Needed to check the past submission. Fails 0→1, Reps→0, EF 1.96→1.64, Interval→1, next 2026-08-06 — tight retry, real signal on whether this is a genuine regression or just a long-gap effect.

**2026-08-04**
- #875 Koko Eating Bananas: conf 5, Fails cleared (2→0, saved right at the park threshold). Reps 0→1, EF 1.86→1.96, Interval→3, next 2026-08-07. Binary-search-on-the-answer clicked independently after two rocky attempts — 08-07 is the real retention test.
- #155 Min Stack: conf 5, Fails cleared (1→0), Reps 0→1, EF 2.00→2.10, Interval→3, next 2026-08-07. Clean recovery on the tight retry after last week's hard fail.

**2026-07-31 (cont.)**
- #155 Min Stack: conf 2, **fail** (19 days late, lateness decay dropped pre-grade Reps 3→2; then Fails 0→1, Reps→0, EF 2.32→2.00, Interval→1, next 2026-08-01). Couldn't find an approach independently — first hard regression after two soft wobbles (conf 3 borderline on 06-26). Tight retry tomorrow.

**2026-07-31**
- #415 Add Strings: **new problem** (Math 0→1, Gap 3→2 — first Math problem, pattern unlocked). Originally attempted 07-29, conf 2 fail needing help (first exposure). Retried independently 07-31, conf 5. SR entry: fail then pass, Reps 0→1, EF 2.50→2.18→2.28, next 2026-08-03.
- #875 Koko Eating Bananas: **new problem** (Binary Search 4→5, Gap 3→2). Backfilled timeline: original attempt 07-29 conf 2 fail (first exposure to binary-search-on-answer, needed a lot of help); second attempt 07-30 conf 2, still a fail (needed to check past solution). Fails 0→1→2 — one more fail auto-parks. Tight retry due today, 2026-07-31.

**2026-07-30**
- #121 Best Time to Buy and Sell Stock: conf 5, but 7 days late against a 3d interval triggered lateness decay again (Reps 1→0 pre-grade, second decay in a row). Reps 0→1, EF 1.96→2.06, Interval 3→3, next 2026-08-02. One-pass trick held up again — the recurring issue is review timing, not retention.

**2026-07-29**
- #1 Two Sum: conf 5, Reps 4→5, EF 2.80→2.90, Interval 50→140, next 2026-12-16. Fifth solve overall, no fails ever recorded — hash map approach fully consolidated, very long horizon now.
- #200 Number of Islands: conf 5, reviewed a day early. Reps 4→5, EF 2.14→2.24, Interval 34→73, next 2026-10-10. First clean pass with no bounds-guard friction reported — the recurring `grid.length-1` off-by-one looks resolved.
- #20 Valid Parentheses: conf 4, Reps 4→5, EF flat 2.54, Interval 39→99, next 2026-11-05. Still a pass, but a new trap this round — pushed to the stack in the wrong place in the loop sequence.
- #543 Diameter of Binary Tree: **new problem** (Trees 7→8, Gap 5→4). Originally attempted 07-26, conf 2 fail needing a lot of help. Retried independently 07-29, conf 5. SR entry: fail then tight-retry pass, Reps 0→1, EF 2.50→2.18→2.28, next 2026-08-01 — this next review is the real retention test given how rocky the start was.
- #695 Max Area of Island: **new problem** (Graphs 2→3, Gap 8→7). Conf 5, fully independent, no hints — leaned directly on the #200 Number of Islands flood-fill template, just swapped the count increment for a running max of recursive area. Bridge problem flagged back on 2026-05-31 for exactly this purpose. New SR entry: Reps 0→1, EF 2.60, next 2026-08-01.

**2026-07-23**
- #100 Same Tree: conf 5, Reps 4→5, EF 2.58→2.68, Interval 42→108, next 2026-11-08. Null-checks-first-then-val-then-recurse pattern fully consolidated.
- #206 Reverse Linked List: conf 5, Reps 4→5, EF 2.46→2.56, Interval 42→103, next 2026-11-03. Clean skip-candidate review, no friction — dummy/prev-curr-next mechanics fully locked in.

**2026-07-20**
- #121 Best Time to Buy and Sell Stock: conf 5, but 5 days late against a 3d interval triggered lateness decay (Reps 1→0 pre-grade). Reps 0→1, EF 1.86→1.96, Interval 3→3, next 2026-07-23. One-pass trick survived the gap — real signal despite the decayed rep count.
- #704 Binary Search: conf 5, Reps 3→4, EF 2.70→2.80, Interval 19→51, next 2026-09-09. Fourth consecutive conf 5 — template fully consolidated.
- #128 Longest Consecutive Sequence: conf 5, Reps 4→5, EF 2.32→2.42, Interval 39→90, next 2026-10-18.
- #338 Counting Bits: conf 5, Reps 3→4, EF 2.26→2.36, Interval 15→34, next 2026-08-23. Fourth consecutive conf 5 — fully locked in.
- #876 Middle of Linked List: conf 5, Reps 3→4, EF 2.80→2.90, Interval 20→56, next 2026-09-14. Used HashMap this time — fourth review, fourth different O(n)-space approach, fast/slow pointer still never attempted despite repeated flags. Flagging as a real gap, not a fluke — see Weak Spots.

**2026-07-15**
- #104 Maximum Depth of Binary Tree: conf 5, Reps 4→5, EF 2.42→2.52, Interval 37→90, next 2026-10-13. Solved with BFS (iterative, level-tracking) this time instead of the original recursive `1 + max(left, right)` — comfortable across both traversal styles now.

**2026-07-14**
- #35 Search Insert Position: conf 5, Reps 3→4, EF 2.38→2.48, Interval 17→40, next 2026-08-23. Third consecutive conf 5 — binary search template fully consolidated.
- #268 Missing Number: conf 5, Reps 3→4, EF 2.80→2.90, Interval 19→53, next 2026-09-05. Fourth consecutive conf 5 — fully locked in, no friction on record.

**2026-07-12**
- #191 Number of 1 Bits: conf 5, Reps 3→4, EF 2.02→2.12, Interval 14→28, next 2026-08-09. Fourth consecutive conf 5 — fully locked in.
- #121 Best Time to Buy and Sell Stock: conf 5, Fails cleared (1→0), Reps 0→1, EF 1.76→1.86, Interval 1→3, next 2026-07-15. Clean recovery the day after the regression — 07-15 review is the real retention test.
- #703 Kth Largest Element in a Stream: conf 5, Reps 1→2, EF 1.86→1.96, Interval 3→7, next 2026-07-19. First clean pass — PriorityQueue API friction appears resolved.

**2026-07-10**
- #346 Moving Average from Data Stream: conf 5, Reps 3→4, EF 2.70→2.80, Interval 18→49, next 2026-08-28. Fourth consecutive conf 5 — Queue/eviction pattern fully locked in.
- #217 Contains Duplicate: conf 5, Reps 3→4, EF 2.80→2.90, Interval 19→53, next 2026-09-01. Fourth consecutive conf 5 — HashSet one-pass fully locked in.
- #133 Clone Graph: conf 5, Reps 3→4, EF 2.24→2.34, Interval 15→34, next 2026-08-13. Second consecutive conf 5 post-dip — up-and-down history looks resolved.
- #15 3Sum: conf 5, Reps 3→4, EF 2.28→2.38, Interval 15→34, next 2026-08-13. Second consecutive conf 5 — duplicate-skip bug appears fully resolved.
- #98 Validate Binary Search Tree: conf 5 (second consecutive), Reps 4→5, EF 2.46→2.56, Interval 40→98, next 2026-10-16.
- #153 Find Minimum in Rotated Sorted Array: conf 5 (second consecutive), Reps 5→6, EF 2.24→2.34, Interval 64→143, next 2026-11-30.
- #121 Best Time to Buy and Sell Stock: conf 2, **fail** (Reps 4→0, EF 2.08→1.76, Interval 33→1, Fails 0→1, next 2026-07-11). Regression after a long stable streak — one-pass optimization didn't surface at all, fell back to O(n²) brute force, needed past submission to recall the one-pass trick.

**2026-07-09**
- #98 Validate Binary Search Tree: conf 5, Reps 3→4, EF 2.36→2.46, Interval 17→40, next 2026-08-19 (superseded next day). First conf 5 — the long-flagged Integer→Long bounds trick surfaced without deliberate effort.
- #153 Find Minimum in Rotated Sorted Array: conf 5, Reps 4→5, EF 2.14→2.24, Interval 30→64, next 2026-09-11 (superseded next day).

**2026-07-08**
- #347 Top K Frequent Elements: conf 5, Reps 2→3, EF 2.34→2.44, Interval 7→16, next 2026-07-24. Third clean pass post-fail — fully consolidated.
- #703 Kth Largest Element in a Stream: conf 4, Fails cleared (2→0), Reps 0→1, EF flat 1.86, Interval 1→3, next 2026-07-11. Recovered right before park threshold — friction now isolated to `pop()`/`poll()` confusion, not heap logic.

**2026-07-07**
- #235 Lowest Common Ancestor of a BST: conf 5, Reps 3→4, EF 2.26→2.36, Interval 15→34, next 2026-08-10. Fourth consecutive conf 5 — fully consolidated.
- #102 Binary Tree Level Order Traversal: conf 5, Reps 3→4, EF 2.38→2.48, Interval 16→38, next 2026-08-14. Third consecutive conf 5 — fully consolidated.
- #226 Invert Binary Tree: conf 5, Reps 3→4, EF 2.36→2.46, Interval 16→38, next 2026-08-14. Fourth consecutive conf 5 — recursion fully consolidated.
- #703 Kth Largest Element in a Stream: conf 2, **fail** (Fails 1→2, Reps stays 0, EF 2.18→1.86, Interval stays 1, next 2026-07-08). Heap cap/insert/evict logic held up independently this time; had to check past submission specifically for `add()`'s return value. Fails now 2/3 — next fail auto-parks.

**2026-07-02**
- #703 Kth Largest Element in a Stream: **new problem** (Heap/Priority Queue 0→1, Gap 7→6). Conf 2 fail, first exposure to `PriorityQueue`. Mixed up `poll()`/`peek()`/`offer()` with `pop()`/`push()` (the latter pair is Deque-only). New SR entry: Reps 0, EF 2.18, Fails 1, tight retry 2026-07-03.

**2026-07-01**
- #3 Longest Substring Without Repeating Characters: conf 5, Reps 3→4, EF 1.92→2.02, Interval 13→25, next 2026-07-26. Fourth consecutive pass, third straight conf 5 — pattern fully consolidated.
- #338 Counting Bits: conf 5, Reps 2→3, EF 2.16→2.26, Interval 7→15, next 2026-07-16. Third conf 5 in a row — retention fully confirmed.

**2026-06-30**
- #5 Longest Palindromic Substring: conf 4, Reps 3→4, EF flat 2.14, Interval 15→32, next 2026-08-01. Same friction as prior reviews: `startIndex = i - len/2` written first, needed nudge to see even-length off-by-one and correct to `i - (len-1)/2`. Implementation otherwise solid.

**2026-06-29**
- #347 Top K Frequent Elements: conf 5, Reps 1→2, EF 2.24→2.34, Interval 3→7, next 2026-07-06. Second clean pass post-fail — Stream sort mechanics confirmed solid.

**2026-06-27**
- #191 Number of 1 Bits: conf 5, Reps 2→3, EF 1.92→2.02, Interval 7→14, next 2026-07-11. Third consecutive conf 5 — bit-masking mechanics fully locked in despite the rough early history.

**2026-06-26**
- #347 Top K Frequent Elements: conf 5, Fails cleared, Reps 0→1, EF 2.14→2.24, Interval→3, next 2026-06-29. Recovered from 06-24 fail — Stream sort mechanics confirmed solid.
- #200 Number of Islands: conf 4 pass, Reps 3→4, EF flat 2.14, Interval 16→34, next 2026-07-30. Forgot `grid.length-1` in bounds guard — same impl-bug family recurring. Aha arrives fast; bounds arithmetic is the persistent weak point.
- #155 Min Stack: conf 3 borderline pass, Reps 2→3, EF 2.46→2.32, Interval 7→16, next 2026-07-12. Forgot a condition — pattern not yet fully automatic despite clicking on prior review.
- #35 Search Insert Position: conf 5, Reps 2→3, EF 2.28→2.38, Interval 7→17, next 2026-07-13. Binary search template solidifying.
- #876 Middle of Linked List: conf 5, Reps 2→3, EF 2.70→2.80, Interval 7→20, next 2026-07-16. Used ArrayList (O(n) space) — third review, third O(n)-space variant, still hasn't used fast/slow pointer. **Hard constraint for 2026-07-16: O(1) fast/slow pointer only.**
- #704 Binary Search: conf 5, Reps 2→3, EF 2.60→2.70, Interval 7→19, next 2026-07-15.
- #11 Container With Most Water: conf 5, Reps 3→4, EF 2.80→2.90, Interval 20→58, next 2026-08-23. Two-pointer fully locked in.

**2026-06-24**
- #15 3Sum: conf 5, Reps 2→3, EF 2.18→2.28, Interval 7→15, next 2026-07-09. Third clean review in a row — the while-vs-if duplicate-skip bug appears resolved.
- #133 Clone Graph: conf 5, Reps 2→3, EF 2.14→2.24, Interval 7→15, next 2026-07-09. Recovered from the fragile conf 3 on 06-16 — good sign, not yet fully trusted given the up-and-down history.
- #33 Search in Rotated Sorted Array: conf 5, Reps 3→4, EF 2.46→2.56, Interval 17→42, next 2026-08-05.
- #49 Group Anagrams: conf 5, Reps 3→4, EF 2.48→2.58, Interval 17→42, next 2026-08-05.
- #347 Top K Frequent Elements: conf 2, **fail** (Fails 0→1, Reps reset 3→0, EF 2.46→2.14, Interval→1, next 2026-06-25). Stream-syntax mechanics for sorting map entries were the trip-up, not the core freq-map approach. Tight retry tomorrow.
- #338 Counting Bits: conf 5, Reps 1→2, EF 2.06→2.16, Interval 3→7, next 2026-07-01. Retention test passed — the worry from 06-21 is resolved.
- #268 Missing Number: conf 5, Reps 2→3, EF 2.70→2.80, Interval 7→19, next 2026-07-13. Two days late (negligible). Third independent conf 5 — fully locked in.

**2026-06-21**
- #338 Counting Bits: conf 5, Fails cleared, Reps 0→1, EF 1.96→2.06, Interval 1→3, next 2026-06-24. Quick recall one day after the fail — user flagged uncertainty about how long it'll stick; 06-24 review is the real signal.
- #217 Contains Duplicate: conf 5, Reps 2→3, EF 2.70→2.80, Interval 7→19, next 2026-07-10. HashSet one-pass, O(n)/O(n) — third clean conf 5, fully locked in.
- #346 Moving Average from Data Stream: conf 5, Reps 2→3, EF 2.60→2.70, Interval 7→18, next 2026-07-09. Third clean conf 5 — Queue/eviction pattern fully consolidated.

**2026-06-20**
- #235 LCA of BST: conf 5, Reps 2→3, EF 2.16→2.26, Interval 7→15, next 2026-07-05. One day late (negligible, no decay) — fourth consecutive clean pass, fully consolidated.
- #191 Number of 1 Bits: conf 5, Reps 1→2, EF 1.82→1.92, Interval 3→7, next 2026-06-27. Retention test passed — second straight conf 5 confirms the bit-masking mechanics genuinely stuck this time.
- #338 Counting Bits: **new problem** (Bit Manipulation 2→3, Gap 3→2). Conf 1 fail, spent several hours to understand. New SR entry: Reps 0, EF 1.96, Fails 1, tight retry 2026-06-21. User flagged Bit Manipulation and DP as low interview-priority going forward — deprioritized in Pattern Targets despite remaining gap.

**2026-06-19**
- #226 Invert Binary Tree: conf 5, Reps 2→3, EF 2.26→2.36, Interval 7→16, next 2026-07-05. Two clean conf-5s in a row, no fail on record — recursion fully locked in.
- #35 Search Insert Position: conf 5, Reps 1→2, EF 2.18→2.28, Interval 3→7, next 2026-06-26. This was the flagged retest after the user worried about forgetting fast post-fail — held up clean.
- #876 Middle of Linked List: conf 5, Reps 1→2, EF 2.60→2.70, Interval 3→7, next 2026-06-26. This was meant to test the fast/slow two-pointer approach instead of HashSet — approach used not confirmed, follow up next review.
- #704 Binary Search: conf 5, Reps 1→2, EF 2.50→2.60, Interval 3→7, next 2026-06-26.
- #98 Validate Binary Search Tree: conf 4, Reps 2→3, EF flat 2.36, Interval 7→17, next 2026-07-06. Took deliberate effort to recall the Integer→Long bounds trick again — correct but not yet automatic.
- #102 Binary Tree Level Order Traversal: conf 5, Reps 2→3, EF 2.28→2.38, Interval 7→16, next 2026-07-05. Two clean conf-5s in a row — "easy to forget" worry fully resolved.

**2026-06-18**
- #155 Min Stack: conf 5, Reps 1→2, EF 2.36→2.46, Interval 3→7, next 2026-06-25. First review after needing AI help on the original solve — clean recall this time, pattern is sticking.
- #3 Longest Substring Without Repeating Characters: conf 5, Reps 2→3, EF 1.82→1.92, Interval 7→13, next 2026-07-01. Second conf-5 in a row after a long fail history — sliding window + hashmap bookkeeping has genuinely consolidated, not just a lucky rep.
- #141 Linked List Cycle: conf 5, Reps 2→3, EF 2.70→2.80, Interval 7→19, next 2026-07-07. Solved with recursion + Set this time — third review, third Set-based variant, still hasn't used Floyd's fast/slow pointer. Long interval now (19d) means little incentive to revisit unless this gets called out directly.

**2026-06-17**
- #191 Number of 1 Bits: conf 5, **Fails cleared** (Reps 0→1, EF 1.72→1.82, Interval→3, next 2026-06-20). Third attempt after two consecutive fails — `&`/`>>>` bit-masking finally consolidated.

**2026-06-16**
- #876 Middle of Linked List: **new problem** (Linked List 3→4, Gap 7→6). Conf 5, solved with HashSet (O(n) space). Canonical approach is fast/slow pointer (O(1) space) — slow moves 1, fast moves 2; when fast reaches end, slow is at middle. Next review 2026-06-19 should test the O(1) approach.
- #704 Binary Search: **new problem** (Binary Search 3→4, Gap 4→3). Conf 4, minor bugs self-fixed. Base template drilled: `while(l<=r)`, `mid=(l+r)/2`, `l=mid+1` / `r=mid-1`. Key distinction from #35: `l<=r` termination (vs `l<r`) and returning -1 when not found (vs `left` as insert position). Reps 0→1, EF 2.50, next 2026-06-19.
- #191 Number of 1 Bits: conf 2, **fail** (Fails 1→2, EF 2.04→1.72, Interval→1, next 2026-06-17). Typo blocked working submission — `&`/`>>>` mechanics still not internalized. One more fail triggers auto-park.
- #133 Clone Graph: conf 3, borderline pass (Reps 1→2, EF 2.28→2.14, Interval→7, next 2026-06-23). Two key mistakes: used HashSet instead of HashMap (need original→clone mapping, not just visited set), and missed wiring neighbors for already-cloned nodes. Still fragile.
- #35 Search Insert Position: conf 4, Fails cleared (Reps 0→1, EF 2.18, Interval→3, next 2026-06-19). Template clicked on retry. User flagged forgetting risk — next review on 06-19 is the real test.

**2026-06-15**
- #5 Longest Palindromic Substring: conf 4, Reps 2→3, EF flat 2.14, Interval 7→15, next 2026-06-30. Third review still hits the same wall: deriving startPoint from (i, len) is slow, plus an `l > 0` vs `l >= 0` off-by-one in the expand loop. Same friction family as prior reviews — worth a dedicated re-derive before the 06-30 review given the long gap.
- #21 Merge Two Sorted Lists: conf 4, Reps 3→4, EF flat 2.48, Interval 17→42, next 2026-07-27. Minor bugs still creeping in — dummy-node pointer pattern is understood but not yet fully automatic.
- #155 Min Stack: **new problem** (Stack 1→2, Gap 6→5). Conf 3, needed AI help. Key insight: maintain auxiliary min-stack tracking the running minimum — on push, push `Math.min(val, minStack.peek())` to min-stack; on pop, pop both; getMin is O(1) via minStack.peek(). New SR entry: Reps 0→1, EF 2.36, next 2026-06-18.
- #35 Search Insert Position: **new problem** (Binary Search 2→3, Gap 5→4). Conf 2 fail, fell back to linear scan (l++ one step at a time) instead of binary search. Core missed step: pick `mid = (l+r)/2` and cut space in half each iteration. When loop exits, `left` is the insert position. Fails 0→1, Interval→1, tight retry tomorrow 2026-06-16.
- #15 3Sum: conf 4, Reps 1→2, EF flat 2.18, Interval 3→7, next 2026-06-22. Two clean reviews in a row — friction narrowed down to one specific bug: `if` instead of `while` for the duplicate-skip steps (`nums[l]==nums[l-1]`, `nums[r]==nums[r+1]`), so a run of 3+ duplicates isn't fully skipped.
- #191 Number of 1 Bits: conf 2, **fail** (Fails 0→1, Reps reset 1→0, EF 2.36→2.04, Interval→1, next 2026-06-16). User retained the high-level concept (loop + count set bits) but couldn't recall the `&`/`>>>` bit-masking mechanics — first exposure was only 3 days ago, too soon to have stuck. Tight retry tomorrow.

**2026-06-14**
- #217 Contains Duplicate: conf 5, Reps 1→2, EF 2.60→2.70, Interval→7, next 2026-06-21.
- #346 Moving Average from Data Stream: conf 5 (up from conf 4 three days ago), Reps 1→2, EF 2.50→2.60, Interval→7, next 2026-06-21. Queue/eviction pattern (`if queue.size() > size: queue.remove()`) is now solid — first review confirmed retention.

**2026-06-13**
- #133 Clone Graph: conf 5, Fails cleared. Fast retry — user attributed it to "both instinct and memory," flagged uncertainty about retention. Reps 0→1, EF 2.18→2.28, Interval→3, next 2026-06-16 (real retention test).

**2026-06-12**
- #226 Invert Binary Tree: conf 5, Reps 1→2, Interval→7, next 2026-06-19.
- #98 Validate Binary Search Tree: conf 4 ("solved fast since done yesterday"), Reps 1→2, EF flat at 2.36, Interval→7, next 2026-06-19.
- #102 Binary Tree Level Order Traversal: conf 5, Reps 1→2, Interval→7, next 2026-06-19. Two clean reviews in a row — the "easy to forget" worry is resolved.
- #235 LCA of BST: conf 5, Reps 1→2, Interval→7, next 2026-06-19.
- #15 3Sum: conf 4, Fails cleared (recovered from yesterday's conf-2 fail). Aha was immediate this time; remaining time went to dedup corner cases. Reps 0→1, EF stable at 2.18, Interval 1→3, next 2026-06-15.
- #133 Clone Graph: **new problem** (Graphs 1→2, Gap 9→8). Conf 2 fail, needed video. Template: DFS/BFS + `Map<Node,Node>` original→clone; `map.put(node, curr)` must happen *before* recursing into neighbors, otherwise cycles → infinite recursion. User's neighbor-wiring loop (`if not in map, recurse; then add map.get(n) to curr.neighbors`) was correct once the put-order was right. Tight retry 2026-06-13.
- #268 Missing Number: **new problem** (Bit Manipulation 1→2, Gap 4→3). Conf 5, independent — second bit-manipulation problem same day, momentum building. New SR entry: Reps 0→1, EF 2.60, next 2026-06-15.
- #191 Number of 1 Bits: **new problem** (Bit Manipulation 0→1, Gap 5→4 — pattern unlocked). Conf 3, first exposure to `&` and `>>>`. Key mental model: `n & 1` masks everything except the rightmost bit; `n >>>= 1` shifts right with zero-fill (unsigned), unlike `>>` which sign-extends. Loop: while `n != 0`, check `(n & 1) == 1` to count, then `n >>>= 1`. New SR entry: Reps 0→1, EF 2.36, next 2026-06-15.

**2026-06-11**
- #217 Contains Duplicate: **new problem** (Arrays & Hashing 5→6, Gap 5→4). Conf 5, independent. One-pass `!set.add(num)`; caught own bug (wrong final return value) by checking against the example output before finalizing — good self-verification habit. Reps 0→1, EF 2.60, next 2026-06-14.
- #15 3Sum: **new problem** (Two Pointers 2→3, Gap 3→2). Conf 2 fail, needed AI — many bugs, classic dedup pitfalls. Got the core insight right *before* coding (sorted array → left++ increases sum, right-- decreases sum → deterministic walk to target=0), but translating that into correct loop/skip logic broke down. Tight retry tomorrow (Fails=1, Interval=1).
- #346 Moving Average from Data Stream: **new problem** (Sliding Window 2→3, Gap 4→3). Conf 4, first time using Java's Queue interface — learned poll()/peek()/offer() (return special value on empty/full) vs remove()/element()/add() (throw exception); ArrayDeque is the default Queue/Deque impl over LinkedList. New SR entry: Reps 0→1, EF 2.50, next 2026-06-14.
- #20 Valid Parentheses: conf 5, Reps 3→4. Two-loop trap (closing→opening map, single stack) is solid. Interval jumps to 39d, next 2026-07-20.
- #3 Longest Substring Without Repeating Characters: conf 5, Reps 1→2. **Two consecutive conf-5/4 reviews** after a long run of fails — sliding window + hashmap bookkeeping has finally consolidated. Interval 3→7, next 2026-06-18, EF still recovering at 1.82.
- #141 Linked List Cycle: conf 5, Reps 1→2. Solved with iterative approach this time vs. recursion-based on first solve — comfortable across both styles. Interval 3→7, next 2026-06-18, EF→2.70.

**2026-06-09**
- #226 Invert Binary Tree: conf 5, Fails cleared. Key moment: resisted urge to overcomplicate — kept the swap simple. Reps 0→1, next 2026-06-12.
- #98 Validate Binary Search Tree: **new problem** (Trees 6→7, Gap 6→5). Conf 3, 3+ attempts, "painful." Aha: BST validity is bound-inheritance, not parent-only comparison — left subtree tightens upper bound to node.val, right subtree tightens lower bound to node.val; a violation can trace back to any ancestor. Trap to remember: use `long` bounds (Integer.MIN/MAX_VALUE edge cases). New SR entry: Reps 0→1, EF 2.36, next 2026-06-12.
- #235 LCA of BST: conf 5, Fails cleared. BST split-point pattern locked. Reps 0→1, next 2026-06-12.
- #102 Binary Tree Level Order Traversal: conf 4, Fails cleared. User flags it as "easy to forget." Reps 0→1, EF stable at 2.18, next 2026-06-12.
- #200 Number of Islands: conf 3. Aha immediate (count fresh flood starts, sink visited). Three impl bugs: `int` instead of `char` in the `'1'` check; `grid.length` instead of `grid.length-1` in bounds; mutating `i`/`j` with `++` inside the recursive call instead of passing `i+1`/`i-1`/`j+1`/`j-1`. Pattern lodged, execution still rough. Reps 2→3, EF 2.28→2.14, next 2026-06-25.

**2026-06-08**
- #102 Binary Tree Level Order Traversal: first solve, grade 2 fail. Overcomplication: passed 2 nodes into DFS method instead of 1. Clean signature: `dfs(TreeNode node, int level, Map<Integer,List<Integer>> map)` — recurse with node.left and node.right separately. LinkedHashMap preserves level order for free.

**2026-06-04**
- #1 Two Sum: conf 5 clean rep, 5d overdue but no decay (Int 18). Reps 3→4, EF 2.70→2.80, Int → 50d, next 2026-07-24. Long horizon now.
- #3 Longest Substring: conf 4 (~30 min). First time deriving without external help — improvement over yesterday's conf 2 fail. Fails cleared, Reps 0→1, next 2026-06-07. Watch the 06-07 rep — if it also drags, treat as still-fragile.
- #235 LCA of BST: conf 5 clean. Fails cleared, Reps 0→1, EF 2.18→2.28, next 2026-06-07. conf 2 fail yesterday → conf 5 today — the one-day honest fail did its job.

**2026-06-02**
- #200 Number of Islands: conf 5, a day early. Reps 1→2, Interval 3→7, next 2026-06-09. The "can repeat, can't explain" gap from the 05-31 same-day retry closed via the 2-day rest — the pattern actually consolidated overnight. First Graph problem locked.
- #3 Longest Substring Without Repeating: conf 2 fail (user proposed 3 but action was "looked at past submission" = grade 2). Reps 3→0, Interval 17→1, Fails 0→1, next 2026-06-03. This is the third struggle in a row on this problem — sliding window + hashmap bookkeeping isn't sticking. If tomorrow's retry fails again (Fails=2), worth a deliberate intervention: walk through the invariant ("window [left..right] has all distinct chars") before coding, or do an easier sliding-window problem first (#643 Maximum Average Subarray I — fixed window, no hashmap).
- #235 LCA of BST: conf 2 fail (user proposed 4 but tried generic recursion, then looked at solution = grade 2). Reps 1→decay→0→0, Interval 3→1, Fails 0→1, EF 2.50→2.18, next 2026-06-03. Pattern of self-overscoring across today's session — #3 and #235 both proposed pass grades after looking at solutions. Honest grades keep the SR schedule honest; otherwise overdue items quietly push further out instead of coming back fast. Tomorrow #3 and #235 both retry.

**2026-05-31**
- #200 Number of Islands: conf 2 fail, **first Graph problem** (Graphs 0→1). Watched + repeated rather than derived — pattern hasn't lodged. Closes the week at 3/3. Tight retry scheduled 2026-06-01 (Interval=1, Fails=1). The aha to bank for tomorrow: counting islands ≠ exploring from a point; count = how many times you *initiate* a fresh flood. Sink mutates the grid (`'1' → '0'`) so the outer scan can't double-count the same blob. Two guards terminate the recursion: out-of-bounds, or cell isn't `'1'`. If conf < 3 again tomorrow, that's 2/3 fails — at 3 the problem auto-parks, so the next rep matters.
- #200 same-day retry: conf 4, with the candid qualifier *"can repeat but not explain"*. Fails cleared, Reps 0→1, next review 2026-06-03. Code-level recall is ahead of conceptual model — same-day retry mostly tests short-term memory, not retention. The 06-03 review is where we find out whether the flood-fill pattern actually stuck. Worth doing one more flood-fill variant (#695 Max Area of Island, #463 Island Perimeter, or #733 Flood Fill itself) before then to cement the "count fresh starts, sink the rest" idea on a different problem.

**2026-05-27**
- #235 Lowest Common Ancestor of a BST: conf 4, new pattern learned — exploit BST ordering instead of generic LCA. If both p and q < node, go left; both > node, go right; otherwise node is the split point = LCA. O(h), no extra space.
- #5 Longest Palindromic Substring: conf 3, first DP-category problem (DP 0→1). Looked up implementation, then bugs reproducing expand-around-center. Key friction: handling odd vs even centers and recovering the substring from the best (start, length). Worth a clean re-derive on next review.

**2026-05-22**
- #33 Search in Rotated Sorted Array: conf 3 — range-check logic slow; index-not-value edge case noted
- #226 Invert Binary Tree: conf 4, 20 min to reconstruct — recursion pattern still needs time to surface

**2026-05-21**
- #11 Container With Most Water: conf 5, first attempt — two-pointer pattern clicked immediately without hints

**2026-05-06**
- #153 retry: conf 3, Fails cleared — concept solid, while-loop termination condition was the bug (left!=mid vs left<right)

**2026-05-04**
- Bulk-logged 6 problems from Blind 75 list (5 new + Two Sum already tracked)
- Two conf-3 borderline passes: #128 Longest Consecutive Sequence, #121 Best Time to Buy and Sell Stock
- #3 Longest Substring took 4 attempts across 4 days — sliding window + hashmap bookkeeping likely culprit
- Two Sum (#1) SR due today — not formally reviewed this session
