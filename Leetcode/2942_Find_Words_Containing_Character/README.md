# 2942. Find Words Containing Character

**Platform:** LeetCode
**Difficulty:** Easy  
**Problem Link:** [View Problem](https://leetcode.com/problems/find-words-containing-character/)
**Submission Date:** 19 Dec 2026
**Language:** java

## Approach

<!-- Describe your approach here -->

## Time & Space Complexity

<!-- Note: See individual solution sections below -->

## Solution 1

```java
class Solution {
    public List<Integer> findWordsContaining(String[] words, char x) {
        ArrayList<Integer> list=new ArrayList<>();
        for(int i=0;i<words.length;i++){
           if(words[i].contains(Character.toString(x))) list.add(i);
        }
        return list;
    }
}
```

### Intuition
Iterate through each word and check whether it contains character x. If yes, add its index to the result list.

### Logic to Be Careful With
Character.toString(x) converts the character into a string because contains() accepts a CharSequence

### Edge Cases Handled
No matches → empty list; multiple matches in one word → index added only once

### Mistakes Made
noneeeeeeeeeeeeeeeeeeeee

**Time Complexity:** O(n)  
**Space Complexity:** O(n)
