# Day 41 – Single Number II

## LeetCode Problem 137

**Topic:** Array | Bit Manipulation

### Problem Description
Given an integer array `nums`, every element appears three times except for one element, which appears exactly once.

Find the single element and return it.

You must implement a solution with O(n) runtime complexity and O(1) extra space.

### Example 1

**Input:**
```java
nums = [2, 2, 3, 2]
```

**Output:**
```text
3
```

**Explanation:** The number 2 appears three times, while 3 appears only once.

### Example 2

**Input:**
```java
nums = [0, 1, 0, 1, 0, 1, 99]
```

**Output:**
```text
99
```

### Approach – Bit Manipulation

- Traverse each of the 32 bit positions.
- Count how many numbers have the current bit set to 1.
- Take the count modulo 3.
- If the remainder is not zero, set that bit in the answer.
- Return the final answer.

### Java Solution

```java
class Solution {
    public int singleNumber(int[] nums) {

        int ans = 0;

        for (int i = 0; i < 32; i++) {
            int count = 0;

            for (int num : nums) {
                if ((num & (1 << i)) != 0) {
                    count++;
                }
            }

            if (count % 3 != 0) {
                ans = ans | (1 << i);
            }
        }

        return ans;
    }
}
```

### Complexity Analysis

| Complexity | Value |
|---|---|
| Time Complexity | O(32 × n) = O(n) |
| Space Complexity | O(1) |

### Key Concepts Learned
- Bit Manipulation
- Bitwise AND (`&`)
- Bitwise OR (`|`)
- Left Shift (`<<`)
- Modulo Operator (`%`)
- Frequency Counting

### Conclusion

This problem helped me understand how bit manipulation can be used to find a unique element when all other elements appear three times.

**Platform:** LeetCode  
**Problem Number:** 137  
**Difficulty:** Medium  
**Language:** Java
