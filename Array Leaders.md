## 01. Array Leaders

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/leaders-in-an-array-1587115620/1?source=explore)

### Problem Description

**Task:** Given an array arr[] of non-negative integers, find all the leaders in the array.An element is considered a leader if it is greater than or equal to all the elements to its right side. The rightmost element is always a leader.Note: The leaders must be returned in the same relative order as they appear in the original array.Examples:Input: arr[] = [16, 17, 4, 3, 5, 2]

#### Examples

##### Example 1

- **Output:**
```text
[17, 5, 2]
```
- **Explanation:** Note that there is nothing greater on the right side of 17, 5 and, 2.

##### Example 2

- **Input:**
```text
arr[] = [10, 4, 2, 4, 1]
```
- **Output:**
```text
[10, 4, 4, 1]Explanation: Note that both of the 4s are in output, as to be a leader an equal element is also allowed on the right. sideInput: arr[] = [5, 10, 20, 40]Output: [40]Explanation: When an array is sorted in increasing order, only the rightmost element is leader.Input: arr[] = [30, 10, 10, 5]Output: [30, 10, 10, 5]Explanation: When an array is sorted in non-increasing order, all elements are leaders.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (4)

#### Solution 1 (C++)

- **Submitted:** 2026-12-20 12:56:40
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> leaders(vector<int>& arr) {
        vector<int> result;
        int n = arr.size();
        int maxRight = -1;

        // Traverse from right to left
        for (int i = n - 1; i >= 0; i--) {
            if (arr[i] >= maxRight) {
                result.push_back(arr[i]);
                maxRight = arr[i];
            }
        }

        // Reverse to maintain the original relative order
        reverse(result.begin(), result.end());
        return result;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-20 12:53:23
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> leaders(vector<int>& arr) {
        vector<int> result;
        int n = arr.size();
        int maxRight = -1;

        // Traverse from right to left
        for (int i = n - 1; i >= 0; i--) {
            if (arr[i] >= maxRight) {
                result.push_back(arr[i]);
                maxRight = arr[i];
            }
        }

        // Reverse to maintain the original relative order
        reverse(result.begin(), result.end());
        return result;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-12-20 12:50:50
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> leaders(vector<int>& arr) {
        vector<int> result;
        int n = arr.size();
        int maxRight = -1;

        // Traverse from right to left
        for (int i = n - 1; i >= 0; i--) {
            if (arr[i] >= maxRight) {
                result.push_back(arr[i]);
                maxRight = arr[i];
            }
        }

        // Reverse to maintain the original relative order
        reverse(result.begin(), result.end());
        return result;
    }
};
```

#### Solution 4 (C++)

- **Submitted:** 2026-12-20 12:48:46
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> leaders(vector<int>& arr) {
        vector<int> result;
        int n = arr.size();
        int maxRight = -1;

        // Traverse from right to left
        for (int i = n - 1; i >= 0; i--) {
            if (arr[i] >= maxRight) {
                result.push_back(arr[i]);
                maxRight = arr[i];
            }
        }

        // Reverse to maintain the original relative order
        reverse(result.begin(), result.end());
        return result;
    }
};
```

*Generated on: 12/20/2026, 1:09:22 PM*