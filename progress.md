# Leetcode Progress Tracker

**Milestones:** 15 by May 31 · 30 by Jun 30 · 50 by Jul 31 · 75 by Aug 31 · 105 by Sep 30
**Started:** 2026-05-01

---

## Weekly Progress
*(Mon–Sun weeks. Target: 3/week)*

| Week | Completed | Target | Status |
|------|-----------|--------|--------|
| 2026-05-25 – 2026-05-31 | 2 | 3 | 🔄 in progress |
| 2026-05-04 – 2026-05-10 | 8 | 3 | ✅ done |
| 2026-05-18 – 2026-05-24 | 4 | 3 | ✅ done |
| 2026-05-11 – 2026-05-17 | 5 | 3 | ✅ done |
| 2026-04-27 – 2026-05-03 | 2 | 3 | ❌ missed |

---

## Stats
- Total solved: 20
- Easy: 12 | Medium: 7 | Hard: 1
- Tracker active since: 2026-05-01

---

## Problem Log
*(sorted most recent first | Attempts = number of submissions before accepted)*

| Date | # | Title | Difficulty | Category | Attempts | Notes |
|------|---|-------|------------|----------|----------|-------|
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
| 11 | Container With Most Water | 2026-05-25 | 2 | 2.70 | 7 | 2026-06-01 | 0 | 0 |
| 33 | Search in Rotated Sorted Array | 2026-05-25 | 2 | 2.46 | 7 | 2026-06-01 | 0 | 0 |
| 572 | Subtree of Another Tree | 2026-05-25 | 3 | 2.04 | 14 | 2026-06-08 | 0 | 0 |
| 100 | Same Tree | 2026-05-21 | 3 | 2.48 | 17 | 2026-06-07 | 0 | 0 |
| 104 | Maximum Depth of Binary Tree | 2026-05-22 | 3 | 2.32 | 16 | 2026-06-07 | 0 | 0 |
| 226 | Invert Binary Tree | 2026-05-22 | 3 | 2.38 | 17 | 2026-06-08 | 0 | 0 |
| 347 | Top K Frequent Elements | 2026-05-24 | 2 | 2.46 | 7 | 2026-05-31 | 0 | 0 |
| 49 | Group Anagrams | 2026-05-24 | 2 | 2.38 | 7 | 2026-05-31 | 0 | 0 |
| 21 | Merge Two Sorted Lists | 2026-05-21 | 2 | 2.38 | 7 | 2026-05-28 | 0 | 0 |
| 206 | Reverse Linked List | 2026-05-18 | 3 | 2.46 | 17 | 2026-06-04 | 0 | 0 |
| 153 | Find Minimum in Rotated Sorted Array | 2026-05-17 | 3 | 2.14 | 14 | 2026-05-31 | 0 | 0 |
| 121 | Best Time to Buy and Sell Stock | 2026-05-19 | 3 | 2.08 | 16 | 2026-06-04 | 0 | 0 |
| 128 | Longest Consecutive Sequence | 2026-05-15 | 3 | 2.22 | 17 | 2026-06-01 | 0 | 0 |
| 3 | Longest Substring Without Repeating Characters | 2026-05-14 | 3 | 2.36 | 17 | 2026-05-31 | 0 | 0 |
| 242 | Valid Anagram | 2026-05-15 | 3 | 2.70 | 18 | 2026-06-02 | 0 | 0 |
| 125 | Valid Palindrome | 2026-05-15 | 3 | 2.70 | 18 | 2026-06-02 | 0 | 0 |
| 1 | Two Sum | 2026-05-12 | 3 | 2.70 | 18 | 2026-05-30 | 0 | 0 |
| 235 | Lowest Common Ancestor of a BST | 2026-05-27 | 1 | 2.50 | 3 | 2026-05-30 | 0 | 0 |
| 5 | Longest Palindromic Substring | 2026-05-27 | 1 | 2.36 | 3 | 2026-05-30 | 0 | 0 |
| 20 | Valid Parentheses | 2026-05-25 | 3 | 2.44 | 16 | 2026-06-10 | 0 | 0 |

---

## Parked Problems
*(Pulled from SR rotation after 3 consecutive fails or manually. Retry after completing bridge problems.)*

| # | Title | Pattern | Parked On | Reason | Bridge Problems |
|---|-------|---------|-----------|--------|-----------------|

*(none currently)*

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
| Arrays & Hashing | 10 | 5 | **5** | 2026-05-20 | 0 | 🔥 urgent |
| Two Pointers | 5 | 2 | **3** | 2026-05-21 | 0 | 🔥 urgent |
| Sliding Window | 6 | 2 | **4** | 2026-05-04 | 0 | 🔥 urgent |
| Stack | 7 | 1 | **6** | 2026-05-05 | 0 | 🔥 urgent |
| Binary Search | 7 | 2 | **5** | 2026-05-22 | 0 | 🔥 urgent |
| Linked List | 10 | 2 | **8** | 2026-05-17 | 0 | 🔥 urgent |
| Trees | 12 | 5 | **7** | 2026-05-27 | 0 | 🔥 urgent |
| Tries | 3 | 0 | **3** | never | — | 🔥 urgent |
| Heap / Priority Queue | 7 | 0 | **7** | never | — | 🔥 urgent |
| Backtracking | 8 | 0 | **8** | never | — | 🔥 urgent |
| Graphs | 10 | 0 | **10** | never | — | 🔥 urgent |
| Dynamic Programming | 12 | 1 | **11** | 2026-05-27 | 0 | 🔥 urgent |
| Greedy | 8 | 0 | **8** | never | — | 🔥 urgent |
| Intervals | 5 | 0 | **5** | never | — | 🔥 urgent |
| Bit Manipulation | 5 | 0 | **5** | never | — | 🔥 urgent |
| Math | 3 | 0 | **3** | never | — | 🔥 urgent |

---

## Category Coverage

| Category | Problems Solved | Coverage Notes |
|----------|----------------|----------------|
| Arrays & Hashing | 5 | Two Sum ✓, Valid Anagram ✓, Longest Consecutive Sequence ✓, Group Anagrams ✓, Top K Frequent Elements ✓ |
| Two Pointers | 2 | Valid Palindrome ✓, Container With Most Water ✓ |
| Sliding Window | 2 | Best Time to Buy and Sell Stock ✓, Longest Substring Without Repeating Characters ✓ |
| Stack | 1 | Valid Parentheses ✓ |
| Binary Search | 2 | Find Minimum in Rotated Sorted Array ✓, Search in Rotated Sorted Array ✓ |
| Linked List | 2 | Reverse Linked List ✓, Merge Two Sorted Lists ✓ |
| Trees | 5 | Invert Binary Tree ✓, Maximum Depth of Binary Tree ✓, Same Tree ✓, Subtree of Another Tree ✓, Lowest Common Ancestor of a BST ✓ |
| Tries | 0 | Not started |
| Heap / Priority Queue | 0 | Not started |
| Backtracking | 0 | Not started |
| Graphs | 0 | Not started |
| Dynamic Programming | 1 | Longest Palindromic Substring ✓ (expand-around-center) |
| Greedy | 0 | Not started |
| Intervals | 0 | Not started |
| Bit Manipulation | 0 | Not started |
| Math | 0 | Not started |

---

## Weak Spots Summary
*(use this to prioritize new problems — fills in as you go)*

- #5 Longest Palindromic Substring (conf 3) — needed implementation, then bugs reproducing it; watch: expand from both odd (i,i) and even (i,i+1) centers, helper returns length, recover substring from best (start,len)
- #100 Same Tree — clicked on retry (conf 5); null checks first, then val, then recurse
- #49 Group Anagrams — clicked on retry (conf 5); sorted char key + computeIfAbsent pattern locked in
- #21 Merge Two Sorted Lists — clicked on retry (conf 5); dummy node pattern locked in
- #572 Subtree of Another Tree (conf 4) — recurring trap: returned isSameTree instead of isSubtree in recursive call; had to check past submission
- #20 Valid Parentheses — cleared on retry (conf 5); trap was two loops; one loop + closing→opening map is the pattern
- #226 Invert Binary Tree — recursion clicked on retry; watch for typos in recursive calls
- #33 Search in Rotated Sorted Array (conf 3) — slowness on range-check step; trap: return the index when mid==target, not the value
- #153 Find Minimum in Rotated Sorted Array (conf 4) — watch: compare values not indexes; while(left<right) is the termination
- #128 Longest Consecutive Sequence — two traps: iterate mySet not nums (duplicates → O(n²)), guard checks start not end of sequence
- #121 Best Time to Buy and Sell Stock (conf 3×2) — sticky concept: left = cheapest buy seen so far, move left when right is cheaper
- #3 Longest Substring Without Repeating Characters (conf 3×2) — recurring friction: left/right both start at 0, while loop condition, moving left pointer inside inner loop

---

## Requested Problems
*(Problems from interviews or specific areas to practice — prioritize these in upcoming sessions)*

| # | Title | Source | Date Added | Status |
|---|-------|--------|------------|--------|

---

## Session Notes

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
