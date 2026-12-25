## 01. Next Greater Element

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1)

### Problem Description

**Task:** Given an array arr[] of integers, calculate the next greater element for each element in the array in the order of their appearance.The next greater element of an element is the nearest element on its right that is greater than the current element. If no greater element exists on the right, the next greater element is -1.ExamplesInput: arr[] = [1, 3, 2, 4]

#### Examples

##### Example 1

- **Output:**
```text
[3, 4, 4, -1]
```
- **Explanation:** The next larger element to 1 is 3, 3 is 4, 2 is 4 and for 4, since it doesn't exist, it is -1.

##### Example 2

- **Input:**
```text
arr[] = [6, 8, 0, 1, 3]
```
- **Output:**
```text
[-1, -1, -1, -1]
```
- **Explanation:** There is no next greater element for any of the elements in the array, so all are -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-25 11:11:27
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> nextLargerElement(vector<int>& arr) {
        // code here
        int n=arr.size();
        stack<int>s1;
        vector<int>ans(n,-1);
        for(int i=0;i<n;i++)
        {
            if(s1.empty())
            {
                s1.push(i);
            }
            while(!s1.empty()&&arr[i]>arr[s1.top()])
            {
                ans[s1.top()]=arr[i];
                s1.pop();
                
            }
            s1.push(i);
        }
        return ans;
        
        
    }
};
```

*Generated on: 25/12/2026, 11:12:15*