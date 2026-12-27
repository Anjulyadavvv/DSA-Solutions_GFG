## 01. Histogram Max Rectangular Area

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-rectangular-area-in-a-histogram-1587115620/1)

### Problem Description

**Task:** Given a histogram represented by an array arr[], where each element of the array denotes the height of the bars in the histogram. All bars have the same width of 1 unit.
Find the largest rectangular area possible in the given histogram, where the rectangle can be formed using a number of contiguous bars.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [60, 20, 50, 40, 10, 50, 60]
```
- **Output:**
```text
100
```
- **Explanation:** We get the maximum by picking bars highlighted above in green (50, and 60). The area is computed = 50 * 2 = 100.

##### Example 2

- **Input:**
```text
arr[] = [3, 5, 1, 7, 5, 9]
```
- **Output:**
```text
15
```
- **Explanation:** We get the maximum by picking bars 7, 5 and 9. The area is computed = 5 * 3 = 15.

##### Example 3

- **Input:**
```text
arr[] = [3]
```
- **Output:**
```text
3
```
- **Explanation:** In this example the largest area would be 3 of height 3 and width 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-27 11:52:38
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
public:
    int getMaxArea(vector<int>& arr) {
        // second approach
        int ans = 0;
        int index;
        stack<int> s1;
        int n = arr.size();

        for (int i = 0; i < n; i++) {
            while (!s1.empty() && arr[i] < arr[s1.top()]) {
                index = s1.top();
                s1.pop();

                if (!s1.empty()) {
                    ans = max(ans, arr[index] * (i - s1.top() - 1));
                }
                else {
                    ans = max(ans, arr[index] * (i - (-1) - 1));
                    // -1 represents the left boundary
                }
            }

            s1.push(i);
        }

        // If elements are still present
        while (!s1.empty()) {
            index = s1.top();
            s1.pop();

            if (!s1.empty()) {
                ans = max(ans, arr[index] * (n - s1.top() - 1));
            }
            else {
                ans = max(ans, arr[index] * n);
            }
        }

        return ans;
    }
};
```

*Generated on: 27/12/2026, 11:53:15*