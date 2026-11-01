# Day 42 – Container With Most Water

## LeetCode Problem 11

**Topic:** Array | Two Pointers

### Problem Description
Given an integer array `height` where each element represents the height of a vertical line, find two lines that together with the x-axis form a container that can hold the maximum amount of water.

Return the maximum amount of water a container can store.

### Example

**Input:**
```java
height = [1,8,6,2,5,4,8,3,7]
```

**Output:**
```text
49
```

**Explanation:**

The maximum water is stored between the lines at index 1 and index 8.

- Width = 8 - 1 = 7
- Height = min(8, 7) = 7
- Maximum Area = 7 × 7 = 49

### Approach – Two Pointer

We use two pointers:

- `left` starts from index 0.
- `right` starts from the last index.
- Calculate the area using the shorter line.
- Update the maximum area.
- Move the pointer pointing to the smaller height.
- Repeat until both pointers meet.

### Java Solution

```java
class Solution {
    public int maxArea(int[] height) {
        int left = 0;
        int right = height.length - 1;

        int ans = 0;

        while (left < right) {
            int width = right - left;

            int h = Math.min(height[left], height[right]);

            int area = width * h;

            ans = Math.max(ans, area);

            if (height[left] < height[right]) {
                left++;
            } else {
                right--;
            }
        }

        return ans;
    }
}
```

### Complexity Analysis

| Complexity | Value |
|---|---|
| Time Complexity | O(n) |
| Space Complexity | O(1) |

### Key Concepts Learned
- Array Traversal
- Two Pointer Technique
- Math.min()
- Math.max()
- Optimization of Brute Force Approach

### Conclusion

This problem helped me understand the Two Pointer technique and how to optimize a solution from O(n²) to O(n) time complexity.

**Platform:** LeetCode  
**Problem Number:** 11  
**Difficulty:** Medium  
**Language:** Java
