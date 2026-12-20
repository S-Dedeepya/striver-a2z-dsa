# 0392. Is Subsequence

**Platform:** LeetCode
**Difficulty:** Easy  
**Problem Link:** [View Problem](https://leetcode.com/problems/is-subsequence/)
**Submission Date:** 20 Dec 2026
**Language:** java

## Approach

<!-- Describe your approach here -->

## Time & Space Complexity

<!-- Note: See individual solution sections below -->

## Solution 1

```java
class Solution {
    public boolean isSubsequence(String s, String t) {
         int i = 0, j = 0;

        while (i < s.length() && j < t.length()) {
            if (s.charAt(i) == t.charAt(j)) {
                i++;
            }
            j++;
        }

        return i == s.length();
    }
}
```

### Intuition
Match each character of s with a character in t, maintaining their order.

### Logic to Be Careful With
Increment i only when characters match; always increment j

### Edge Cases Handled
Empty s → true; empty t with non-empty s → false.

### Mistakes Made
noooooooooooooooooooooooooooooooo

**Time Complexity:** O(n)  
**Space Complexity:** O(1)
