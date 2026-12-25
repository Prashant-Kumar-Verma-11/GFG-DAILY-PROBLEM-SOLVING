## 01. Duplicates in Limited Range Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-duplicates-in-an-array/1?source=explore)

### Problem Description

**Task:** Given an array arr[] of size n, containing elements from the range 1 to n, and each element appears at most twice, return an array of all the integers that appears twice.Note: You can return the elements in any order.Examples:Input: arr[] = [2, 3, 1, 2, 3]

#### Examples

##### Example 1

- **Output:**
```text
[2, 3]
```
- **Explanation:** 2 and 3 occur more than once in the given array.Input: arr[] = [3, 1, 2] Output: []Explanation: There is no repeating element in the array, so the output is empty.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-25 22:32:51
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> findDuplicates(vector<int>& arr) {
        // code here
        vector<int> result;
        
        for (int i = 0; i < arr.size(); i++) {
            int idx = abs(arr[i]) - 1;
            
            if (arr[idx] < 0) {
                result.push_back(idx + 1);
            } else {
                arr[idx] = -arr[idx];
            }
        }
        
        return result;
    }
};
```

*Generated on: 12/25/2026, 10:33:27 PM*