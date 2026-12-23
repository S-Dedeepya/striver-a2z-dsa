# 3884. First Matching Character From Both Ends

**Platform:** LeetCode
**Difficulty:** Easy  
**Problem Link:** [View Problem](https://leetcode.com/problems/first-matching-character-from-both-ends/)
**Submission Date:** 23 Dec 2026
**Language:** java

## Approach

<!-- Describe your approach here -->

## Time & Space Complexity

<!-- Note: See individual solution sections below -->

## Solution 1

```java
class Solution {
    public int firstMatchingIndex(String s) {
        for(int i=0;i<s.length();i++){
            if(s.charAt(i)==s.charAt(s.length()-1-i)){
                return i;
            }
        }
        return -1;
    }
}
```

### Intuition
- Traverse the string and compare each character with its mirror character from the opposite end. Return the first index where both characters match.

### Logic to Be Careful With
s.charAt(s.length()-1-i) calculates the mirrored index.

### Edge Cases Handled
Empty string → -1; no matching mirrored characters → -1

### Mistakes Made
noneeeeeeeeeeeeeeeeeeeeeeeeeeee

**Time Complexity:** O(n)  
**Space Complexity:** O(1)
