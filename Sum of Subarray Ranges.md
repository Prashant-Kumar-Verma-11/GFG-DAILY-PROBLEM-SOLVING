## 01. Sum of Subarray Ranges

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-subarray-ranges--102202/1)

### Problem Description

**Task:** Given an integer array arr[], find the sum of the ranges of all possible non-empty subarrays. The range of a subarray is defined as the difference between its maximum and minimum elements (i.e., maximum - minimum).Note: The sum of all subarray ranges is guaranteed to fit in a 32-bit signed integer.Examples:Input: arr[] = [1, 2, 3]Output: 4Explanation: All possible non-empty subarrays and their corresponding ranges are:[1] - > 1 - 1 = 0[2] - > 2 - 2 = 0[3] - > 3 - 3 = 0[1, 2] - > 2 - 1 = 1[2, 3] - > 3 - 2 = 1[1, 2, 3] - > 3 - 1 = 2Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 1 + 1 + 2 = 4.Input: arr[] = [-32, 0, -2, 72]Output: 318Explanation: All possible non-empty subarrays and their corresponding ranges are:[-32] - > -32 - (-32) = 0[0] - > 0 - 0 = 0[-2] - > -2 - (-2) = 0[72] - > 72 - 72 = 0[-32, 0] - > 0 - (-32) = 32[0, -2] - > 0 - (-2) = 2[-2, 72] - > 72 - (-2) = 74[-32, 0, -2] - > 0 - (-32) = 32[0, -2, 72] - > 72 - (-2) = 74[-32, 0, -2, 72] - > 72 - (-32) = 104Therefore, the sum of all subarray ranges is 0 + 0 + 0 + 0 + 32 + 2 + 74 + 32 + 74 + 104 = 318.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 21:32:59
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int subarrayRanges(vector<int>& arr) {
        int n = arr.size();
        long long totalMax = 0, totalMin = 0;
        stack<int> st;

        for (int i = 0; i <= n; i++) {
            while (!st.empty() && (i == n || arr[st.top()] > arr[i])) {
                int mid = st.top();
                st.pop();
                int left = st.empty() ? -1 : st.top();
                int right = i;
                totalMin += (long long)arr[mid] * (mid - left) * (right - mid);
            }
            st.push(i);
        }

        while (!st.empty()) st.pop();

        for (int i = 0; i <= n; i++) {
            while (!st.empty() && (i == n || arr[st.top()] < arr[i])) {
                int mid = st.top();
                st.pop();
                int left = st.empty() ? -1 : st.top();
                int right = i;
                totalMax += (long long)arr[mid] * (mid - left) * (right - mid);
            }
            st.push(i);
        }

        return (int)(totalMax - totalMin);
    }
};
```

*Generated on: 12/29/2026, 9:33:36 PM*