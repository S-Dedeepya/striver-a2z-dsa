# 2108. Find First Palindromic String in the Array

**Platform:** LeetCode
**Difficulty:** Easy  
**Problem Link:** [View Problem](https://leetcode.com/problems/find-first-palindromic-string-in-the-array/)
**Submission Date:** 18 Dec 2026
**Language:** java

## Approach

<!-- Describe your approach here -->

## Time & Space Complexity

<!-- Note: See individual solution sections below -->

## Solution 1

```java
class Solution {
    public String firstPalindrome(String[] words) {
        for(int k=0;k<words.length;k++){
            String s=words[k];
            int i=0;
            int j=words[k].length()-1;
            boolean found=true;
            while(i<=j){
                if(s.charAt(i)!=s.charAt(j)){
                    found=false;
                    break;
                }else{
                    i++;
                    j--;
                }
            }
            if(found){
                return words[k];
            }
        }
        return "";
    }
}
```

### Intuition
Check each word using two pointers (i from the beginning and j from the end). If all corresponding characters match, return the first palindrome.

### Logic to Be Careful With
i <= j handles both odd and even lengths.

### Edge Cases Handled
No palindrome → ""; single-character words are palindromes

### Mistakes Made
noneeeeeeeeeeeeeeeeeeeeeeeee

**Time Complexity:** O(n^2)  
**Space Complexity:** O(1)
