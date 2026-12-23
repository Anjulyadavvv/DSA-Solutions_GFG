## 01. Next Greater in Circular Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/next-greater-element/1)

### Problem Description

**Task:** Given a circular integer array arr[], the task is to determine the next greater element (NGE) for each element in the array.The next greater element of an element arr[i] is the first element that is greater than arr[i] when traversing circularly. If no such element exists, return -1 for that position.Note: Since the array is circular, after reaching the last element, the search continues from the beginning until we have looked at all elements once.Examples: Input: arr[] = [1, 3, 2, 4]

#### Examples

##### Example 1

- **Output:**
```text
[2, 3, -1, 2, 2] The next greater element for 0 is 2. The next greater element for 2 is 3. The next greater element for 3 does not exist, so return -1. The next greater element for 1 is 2 (from circular traversal). The next greater element for 1 is 2 (from circular traversal).Constraints:1 ≤ arr.size() ≤ 10⁵^0 ≤ arr[i] ≤ 10⁶
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-24 01:22:23
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> nextGreater(vector<int> &arr) {
        // code here
        stack<int>s1;
        vector<int>ans(arr.size(),-1);
        int n=arr.size();
        //since its circular arr so we have to check for last element as well
        for(int i=0;i<2*n;i++)
        {
            int index=i%n;
            while(!s1.empty() && arr[index]>arr[s1.top()])
            {
                ans[s1.top()]=arr[index];
                s1.pop();
            }
            
                
            s1.push(index);
    
        }
        return ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-24 01:21:59
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> nextGreater(vector<int> &arr) {
        // code here
        stack<int>s1;
        vector<int>ans(arr.size(),-1);
        int n=arr.size();
        //since its circular arr so we have to check for last element as well
        for(int i=0;i<2*n;i++)
        {
            int index=i%n;
            while(!s1.empty() && arr[index]>arr[s1.top()])
            {
                ans[s1.top()]=arr[index];
                s1.pop();
            }
            if(i<n)
            {
                
            s1.push(index);
            }
        }
        return ans;
    }
};
```

*Generated on: 24/12/2026, 01:22:55*