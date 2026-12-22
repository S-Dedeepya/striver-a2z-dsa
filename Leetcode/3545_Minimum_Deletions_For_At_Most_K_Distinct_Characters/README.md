# 3545. Minimum Deletions for At Most K Distinct Characters

**Platform:** LeetCode
**Difficulty:** Easy  
**Problem Link:** [View Problem](https://leetcode.com/problems/minimum-deletions-for-at-most-k-distinct-characters/)
**Submission Date:** 22 Dec 2026
**Language:** java

## Approach

<!-- Describe your approach here -->

## Time & Space Complexity

<!-- Note: See individual solution sections below -->

## Solution 1

```java
class Solution {
    public int minDeletion(String s, int k) {
        int[] arr=new int[26];
        for(int i=0;i<s.length();i++){
            arr[s.charAt(i)-'a']++;
        }
        Arrays.sort(arr);
        int count=0;
        for(int i=0;i<26-k;i++){
            count+=arr[i];
        }
        return count;
    }
}
```

### Intuition
Count the frequency of each lowercase letter, sort the frequency array, and delete all occurrences of the 26-k least frequent characters.

### Logic to Be Careful With
arr[s.charAt(i)-'a']++ calculates character frequency; Arrays.sort(arr) sorts frequencies in ascending order; count += arr[i] adds the deletions needed for the least frequent characters.

### Edge Cases Handled
k = 26 → 0 deletions; k greater than or equal to the number of distinct characters → 0 deletions; k = 0 → delete all characters.

### Mistakes Made
No logical mistakes, assuming 0 <= k <= 26 and lowercase English letters.

**Time Complexity:** O(n)  
**Space Complexity:** O(1)
