# 2974. Minimum Number Game

**Platform:** LeetCode
**Difficulty:** Easy  
**Problem Link:** [View Problem](https://leetcode.com/problems/minimum-number-game/)
**Submission Date:** 16 Dec 2026
**Language:** java

## Approach

<!-- Describe your approach here -->

## Time & Space Complexity

<!-- Note: See individual solution sections below -->

## Solution 1

```java
class Solution {
    public int[] numberGame(int[] nums) {
        int[] arr=new int[nums.length];
        Arrays.sort(nums);
        for(int i=0;i<nums.length;i+=2){
            arr[i]=nums[i+1];
            arr[i+1]=nums[i];
        }
        return arr;
    }
}
```

### Intuition
- Alice and Bob take turns picking the smallest available number.
- Alice picks the smallest number first, then Bob picks the next smallest.
- Bob gives Alice his picked number, and Alice gives Bob hers.
- Sort the array in ascending order and swap every adjacent pair.
- Store the swapped values in a new array.

### Logic to Be Careful With
- Arrays.sort(nums); — sorts the numbers in ascending order.
- for(int i = 0; i < nums.length; i += 2) — processes elements in pairs.
- arr[i] = nums[i+1]; — places the second element first.
- arr[i+1] = nums[i]; — places the first element second.
- Using a separate arr ensures the original sorted array isn't modified during swapping.

### Edge Cases Handled
- Two elements: swaps the two numbers correctly.
- Duplicate elements: works correctly, including repeated values.
- Already sorted array: still performs the required pairwise swaps.
- Negative numbers: works correctly because sorting handles negative values.
- Empty array: returns an empty array.

### Mistakes Made
- No logical mistakes. Your solution is correct under the problem's constraints.
- One important assumption: nums.length must be even because you access i + 1 in every iteration.

**Time Complexity:** O(n log n)  
**Space Complexity:** O(n)
