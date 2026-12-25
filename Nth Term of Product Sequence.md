## 01. Nth Term of Product Sequence

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nth-term-in-product-of-previous-k-terms-series/1)

### Problem Description

**Task:** Given an integer n and an array arr[] of size k, representing the first k terms of a sequence, find the term F(n). Each subsequent term is defined as the product of the previous k terms.The sequence is defined as follows:F(i) = arr[i], for 0 ≤ i < k.F(i) = F(i - 1) × F(i - 2) × ... × F(i - k), for i ≥ k.Here, F(i) represents the term at index i. Since the answer can be very large, return it modulo 10⁹ + 7.Note: The sequence follows zero-based indexing.Examples:Input: n = 5, arr[] = [1, 2]Output: 32Explanation: Each term is the product of the previous two terms. The sequence is [1, 2, 2, 4, 8, 32]. Therefore, F_5 = 32.Input: n = 5, arr[] = [1, 2, 3]Output: 648Explanation: Each term is the product of the previous three terms. The sequence is [1, 2, 3, 6, 36, 648]. Therefore, F_5 = 648.Input: n = 7, arr[] = [2, 3]Output: 408146688Explanation: The sequence is [2, 3, 6, 18, 108, 1944, 209952, 408146688]. Therefore, F_7 = 408146688.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-25 22:03:14
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int findNthTerm(int n, vector<int>& arr) {
        // code here
        const long long MOD = 1e9 + 7;
        
        auto power = [&](long long base, long long exp) {
            long long res = 1;
            base %= MOD;
            while (exp > 0) {
                if (exp & 1) res = (res * base) % MOD;
                base = (base * base) % MOD;
                exp >>= 1;
            }
            return res;
        };
        
        int k = arr.size();
        if (n < k) {
            return arr[n] % MOD; 
        }
        
        vector<long long> F(n + 1);
        long long prod = 1;
        for (int i = 0; i < k; ++i) {
            F[i] = arr[i] % MOD;
            prod = (prod * F[i]) % MOD;
        }
        
        F[k] = prod;
        for (int i = k + 1; i <= n; ++i) {
            long long sq = (F[i - 1] * F[i - 1]) % MOD;
            long long inv = power(F[i - k - 1], MOD - 2);
            F[i] = (sq * inv) % MOD;
        }
        
        return static_cast<int>(F[n]);
    }
};
```

*Generated on: 12/25/2026, 10:04:05 PM*