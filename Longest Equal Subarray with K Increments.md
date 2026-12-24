## 01. Longest Equal Subarray with K Increments

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-equal-subarray-with-at-most-k-increments/1)

### Problem Description

**Task:** Given an array arr[] of positive integers and an integer k, find the maximum length of a contiguous subarray whose elements can be made equal using at most k increments.In one operation, you can increment any element of the array by 1. An element can be incremented multiple times, but the total number of operations must not exceed k.Note: You can only increase the elements, not decrease them.Examples:Input: arr[] = [2, 4, 8, 5, 9, 6], k = 6Output: 3Explanation: The subarray [8, 5, 9] can be converted into [9, 9, 9] using 5 increments. Hence, the maximum possible length is 3.Input: arr[] = [2, 2, 4], k = 10Output: 3Explanation: The entire array can be converted into [4, 4, 4] using 4 increments.Input: arr[] = [1, 2, 3, 4], k = 2Output: 2Explanation: The subarray [1, 2] can be converted into [2, 2] using 1 increment. No subarray of length 3 can be made equal within 2 increments.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-24 23:17:36
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int longestEqualK(vector<int>& arr, int k) {
        int n = arr.size();
        deque<int> dq; 
        long long windowSum = 0;
        int left = 0;
        int maxLen = 0;

        for (int right = 0; right < n; right++) {
            windowSum += arr[right];

            while (!dq.empty() && arr[dq.back()] <= arr[right]) {
                dq.pop_back();
            }
            dq.push_back(right);

            while (!dq.empty() && (1LL * (right - left + 1) * arr[dq.front()] - windowSum) > k) {
                windowSum -= arr[left];
                if (dq.front() == left) {
                    dq.pop_front();
                }
                left++;
            }

            maxLen = max(maxLen, right - left + 1);
        }

        return maxLen;
    }
};
```

*Generated on: 12/24/2026, 11:18:15 PM*