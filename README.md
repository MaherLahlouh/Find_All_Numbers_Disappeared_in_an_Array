# Find All Disappeared Numbers in an Array

## Problem Description

Given an array `nums` of `n` integers where `1 ≤ nums[i] ≤ n` (each integer is in the range `[1, n]`), return an array containing all the integers in the range `[1, n]` that **do not appear** in `nums`.

### Example

**Input:**
```java
nums = [4, 3, 2, 7, 8, 2, 3, 1]

Approach Overview
This problem can be solved efficiently by leveraging the input array itself to track which numbers have appeared, using index-based marking. Since all values are positive and bounded by the array size, we can use the sign of each element as an indicator of presence—without allocating extra space for a hash set or boolean array.

Key ideas:

Use the absolute value of each element to compute a valid array index.
Mark visited indices by negating the value at that index.
In a second pass, any index with a positive value corresponds to a missing number (index + 1).
This method ensures optimal performance with constant auxiliary space (excluding the output list).

Complexity Analysis
Time Complexity: O(n) — The algorithm makes two linear passes through the array.
Space Complexity: O(1) — No additional space is used apart from the output list (which is not counted toward space complexity as per standard LeetCode conventions).
Problem Source
LeetCode: Find All Disappeared Numbers in an Array
Notes for Java Implementation
Be mindful of modifying the input array if the caller expects it to remain unchanged.
Use Math.abs() when accessing values to handle potential negation during marking.
The result should be returned as a List<Integer>, typically using ArrayList