# 0387. First Unique Character in a String

**Platform:** LeetCode
**Difficulty:** Easy  
**Problem Link:** [View Problem](https://leetcode.com/problems/first-unique-character-in-a-string/)
**Submission Date:** 21 Dec 2026
**Language:** java

## Approach

<!-- Describe your approach here -->

## Time & Space Complexity

<!-- Note: See individual solution sections below -->

## Solution 1

```java
class Solution {
    public int firstUniqChar(String s) {
        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++) {
            freq[s.charAt(i) - 'a']++;
        }
        for (int i = 0; i < s.length(); i++) {
            if (freq[s.charAt(i) - 'a'] == 1) {
                return i;
            }
        }
        return -1;
        
    }
}
```

### Intuition
Count every character's frequency in one pass, then scan the original string left-to-right (never the map) and return the first character with a count of 1.

### Logic to Be Careful With
: Avoid O(n²) nested loops/.count() calls and out-of-bounds 26-size arrays on non-lowercase input—the optimal two-pass approach runs in O(n) time and O(1) space (or O(k) for Unicode).

### Edge Cases Handled
ALLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLLL

### Mistakes Made
NOOOOOOOOOOOOOOOOOOOOOOOOO

**Time Complexity:** O(n)  
**Space Complexity:** O(n)
