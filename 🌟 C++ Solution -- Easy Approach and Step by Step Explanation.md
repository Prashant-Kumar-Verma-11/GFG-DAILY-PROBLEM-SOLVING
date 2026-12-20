## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1)

### Problem Description

**Task:** Given two strings s1 and s2, find the length of the longest substring that appears in both strings.Note: The comparison is case-sensitive, meaning uppercase and lowercase characters are considered different (e.g., 'A' ≠ 'a').Examples:Input: s1 = "acbc", s2 = "abc"Output: 2Explanation: The longest common substring is "bc", which has a length of 2.Input: s1 = "YZ", s2 = "yz"

#### Examples

##### Example 1

- **Output:**
```text
0Explanation: Comparison is case-sensitive, so 'Y' ≠ 'y' and 'Z' ≠ 'z'. Hence, no common substring exists.Input: s1 = "abc", s2 = ""Output: 0Explanation: Since the second string is empty, no common substring exists.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(m * n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (5)

#### Solution 1 (C++)

- **Submitted:** 2026-12-20 16:32:59
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int longCommSubstr(string& s1, string& s2) {
        int n = s1.size();
        int m = s2.size();

        // Keep the DP array sized to the shorter string to minimize space
        if (n < m) {
            return longCommSubstr(s2, s1);
        }

        vector<int> prev(m + 1, 0), curr(m + 1, 0);
        int maxLen = 0;

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (s1[i - 1] == s2[j - 1]) {
                    curr[j] = prev[j - 1] + 1;
                    maxLen = max(maxLen, curr[j]);
                } else {
                    curr[j] = 0;
                }
            }
            prev = curr;
        }

        return maxLen;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-20 16:28:01
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int longCommSubstr(string& s1, string& s2) {
        int n = s1.size();
        int m = s2.size();

        // Keep the DP array sized to the shorter string to minimize space
        if (n < m) {
            return longCommSubstr(s2, s1);
        }

        vector<int> prev(m + 1, 0), curr(m + 1, 0);
        int maxLen = 0;

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (s1[i - 1] == s2[j - 1]) {
                    curr[j] = prev[j - 1] + 1;
                    maxLen = max(maxLen, curr[j]);
                } else {
                    curr[j] = 0;
                }
            }
            prev = curr;
        }

        return maxLen;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-12-20 16:18:29
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int longCommSubstr(string& s1, string& s2) {
        int n = s1.size();
        int m = s2.size();

        // Keep the DP array sized to the shorter string to minimize space
        if (n < m) {
            return longCommSubstr(s2, s1);
        }

        vector<int> prev(m + 1, 0), curr(m + 1, 0);
        int maxLen = 0;

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (s1[i - 1] == s2[j - 1]) {
                    curr[j] = prev[j - 1] + 1;
                    maxLen = max(maxLen, curr[j]);
                } else {
                    curr[j] = 0;
                }
            }
            prev = curr;
        }

        return maxLen;
    }
};
```

#### Solution 4 (C++)

- **Submitted:** 2026-12-20 12:23:01
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int longCommSubstr(string& s1, string& s2) {
        int n = s1.size();
        int m = s2.size();

        // Keep the DP array sized to the shorter string to minimize space
        if (n < m) {
            return longCommSubstr(s2, s1);
        }

        vector<int> prev(m + 1, 0), curr(m + 1, 0);
        int maxLen = 0;

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (s1[i - 1] == s2[j - 1]) {
                    curr[j] = prev[j - 1] + 1;
                    maxLen = max(maxLen, curr[j]);
                } else {
                    curr[j] = 0;
                }
            }
            prev = curr;
        }

        return maxLen;
    }
};
```

#### Solution 5 (C++)

- **Submitted:** 2026-12-20 12:20:58
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int longCommSubstr(string& s1, string& s2) {
        int n = s1.size();
        int m = s2.size();

        // Keep the DP array sized to the shorter string to minimize space
        if (n < m) {
            return longCommSubstr(s2, s1);
        }

        vector<int> prev(m + 1, 0), curr(m + 1, 0);
        int maxLen = 0;

        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= m; j++) {
                if (s1[i - 1] == s2[j - 1]) {
                    curr[j] = prev[j - 1] + 1;
                    maxLen = max(maxLen, curr[j]);
                } else {
                    curr[j] = 0;
                }
            }
            prev = curr;
        }

        return maxLen;
    }
};
```

*Generated on: 12/20/2026, 4:33:06 PM*