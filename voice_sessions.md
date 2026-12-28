# LeetCode Voice Sessions

This log records oral LeetCode reviews with ChatGPT independently from code-tested solves and the SM-2 queue in `progress.md`.

## Logging rules
- Log a voice session only after the conversation provides enough detail for an evidence-based recap.
- Include the date, problem number/title, mode (voice or coding), independently recalled approach, hints required, edge cases, Java API weaknesses, whether code passed tests, and proposed next review.
- Do not treat a verbal explanation as a tested LeetCode solution or silently change the existing SM-2 schedule.
- Keep entries concise; do not publish raw transcripts or unrelated personal information.
- At the start of coaching, read this file alongside `progress.md` and recent relevant Read AI LeetCode meetings.

## Session records

### 2026-12-28 — Meeting Rooms I & II and complexity (voice)
- #253: oral confidence 2/5, guided recall. Sorted by start independently; min-heap identified after hints. Reconstructed poll if start >= peek, offer end, return size. Equality correct independently. Comparator overflow, poll vs pop, invariant and complexity needed coaching.
- #252: oral confidence 2/5, adjacent interval method disclosed before independent attempt; correctly restated overlap and sorting complexity.
- Complexity drill: HashMap average O(n) time/O(n) space correct; sorting O(n log n) correct after review; heap offer/poll O(log k), peek O(1) corrected; bounded top-k O(n log k) time/O(k) space, fixed five O(n)/O(1). Confused max/min heap and space n vs k; revisit.
- At oral stage no code tested. Later same session #253 coded on NeetCode; user reports all tests passed. Needed help with List<Interval>.sort((a,b) -> Integer.compare(a.start,b.start)); coach grade 3/5, not independent cold solve. Coding SM-2 next Dec 31; independent oral review recommended Dec 29. #252 remains oral only.

