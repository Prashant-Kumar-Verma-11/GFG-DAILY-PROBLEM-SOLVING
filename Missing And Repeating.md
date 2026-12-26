## 01. Missing And Repeating

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-missing-and-repeating2512/1?source=explore)

### Problem Description

**Task:** Given an unsorted array arr[] of size n, containing elements from the range 1 to n, it is known that one number in this range is missing, and another number occurs twice in the array, find the both numbers.Examples:Input: arr[] = [2, 2]

#### Examples

##### Example 1

- **Output:**
```text
[3, 2]
```
- **Explanation:** Repeating number is 3 and the missing number is 2.Input: arr[] = [4, 3, 6, 2, 1, 1]Output: [1, 5]Explanation: Repeating number is 1 and the missing number is 5.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-26 23:32:41
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> findTwoElement(vector<int>& arr) {
        // code here
        long long n = arr.size();
        
        long long expectedSum = n * (n + 1) / 2;
        long long expectedSqSum = n * (n + 1) * (2 * n + 1) / 6;
        
        long long actualSum = 0;
        long long actualSqSum = 0;
        for (int num : arr) {
            long long val = num;
            actualSum += val;
            actualSqSum += val * val;
        }
        
        long long diff = actualSum - expectedSum;
        
        long long sqDiff = actualSqSum - expectedSqSum;
        
        long long sumRM = sqDiff / diff;
        
        long long repeating = (diff + sumRM) / 2;
        long long missing = sumRM - repeating;
        
        return {(int)repeating, (int)missing};
    }
};
```

*Generated on: 12/26/2026, 11:33:16 PM*