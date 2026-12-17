# 3019. Number of Changing Keys

**Platform:** LeetCode
**Difficulty:** Easy  
**Problem Link:** [View Problem](https://leetcode.com/problems/number-of-changing-keys/)
**Submission Date:** 17 Dec 2026
**Language:** java

## Approach

<!-- Describe your approach here -->

## Time & Space Complexity

<!-- Note: See individual solution sections below -->

## Solution 1

```java
class Solution {
    public int countKeyChanges(String s) {
        int count=0;
        for(int i=0;i<s.length()-1;i++){
            if(Character.toLowerCase(s.charAt(i))!= Character.toLowerCase(s.charAt(i+1))){
                count++;
            }
        }
        return count;
    }
}
```

### Intuition
Compare adjacent characters after converting both to lowercase; increment count whenever they differ

### Logic to Be Careful With
Loop runs until s.length()-1 to avoid index errors

### Edge Cases Handled
Handles uppercase/lowercase differences correctly.

### Mistakes Made
noneeeeeeeeeeeeeeeeeeeeeee

**Time Complexity:** O(n)  
**Space Complexity:** O(1)
