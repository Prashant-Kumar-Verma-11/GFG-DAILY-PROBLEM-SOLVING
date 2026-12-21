## 01. Second Largest

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/second-largest3735/1)

### Problem Description

**Task:** Given an array of positive integers arr[], return the second largest element from the array. If the second largest element doesn't exist then return -1.Note: The second largest element should not be equal to the largest element.Examples:Input: arr[] = [12, 35, 1, 10, 34, 1]

#### Examples

##### Example 1

- **Output:**
```text
-1
```
- **Explanation:** The largest element of the array is 10 and the second largest element does not exist.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-21 15:46:54
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int getSecondLargest(vector<int> &arr) {
        int largest = -1;
        int secondLargest = -1;

        for (int num : arr) {
            if (num > largest) {
                secondLargest = largest;
                largest = num;
            } else if (num > secondLargest && num < largest) {
                secondLargest = num;
            }
        }

        return secondLargest;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2025-08-21 23:21:38
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int getSecondLargest(vector<int> &arr) {
        // code here
         int n = arr.size();

    if (n < 2) return -1; // Not enough elements

    int largest = INT_MIN;
    int secondLargest = INT_MIN;

    for (int num : arr) {
        if (num > largest) {
            secondLargest = largest;
            largest = num;
        }
        else if (num > secondLargest && num < largest) {
            secondLargest = num;
        }
    }

    // If secondLargest wasn't updated, return -1
    return (secondLargest == INT_MIN) ? -1 : secondLargest;
    }
};
```

*Generated on: 12/21/2026, 3:47:21 PM*