## 01. Make Array Beautiful

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/make-the-array-beautiful--170647/1)

### Problem Description

**Task:** Given an array of negative and non-negative integers. You need to make the array beautiful.
An array is beautiful if two adjacent integers, arr[i] and arr[i+1] are either negative or positive. You can do the following operation any number of times until the array becomes beautiful.
If two adjacent are different i.e. one of them is negative and other is positive, remove them.
Return the beautiful array after performing the above operation.
An empty array is also a beautiful array.
There can be multiple beautiful output arrays. For consistencty with the test cases, scan the array from left to right for removing two adjacent.

> **Note:** 0 is considered a positive number in this context.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [4, 2,-2, 1]
```
- **Output:**
```text
[4, 1]
```
- **Explanation:** As at indices 1 and 2 , 2 and -2 have different sign, they are removed. And the the final array is: [4, 1].

##### Example 2

- **Input:**
```text
arr[] = [2,-2, -1, 1]
```
- **Output:**
```text
[]
```
- **Explanation:** As at indices 0 and 1, 2 and -2 have different sign, so they are removed. Now the array is 1 -1.Now 1 and -1 are also removed as they have different sign. So the final array is empty.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-20 00:25:51
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> makeBeautiful(vector<int> arr) {
        // code here
        stack<int>s;
        for(int i=0;i<arr.size();i++)
        {
            if(s.empty())
            {
                s.push(arr[i]);
            }
            else if(arr[i]>=0)
            {
                if(s.top()>=0)
                {
                    s.push(arr[i]);
                }
                else 
                s.pop();
            }
            else 
            
            {
                if(s.top()<0)
                {
                    s.push(arr[i]);
                }
                else 
                s.pop();
            }
            
        }
        //creating array to store final output
        vector<int>ans(s.size());
        int i=s.size()-1;
        while(!s.empty())
        {
            ans[i]=s.top();
            i--;
            s.pop();
            
            }
            return ans;
    }
};
```

*Generated on: 20/12/2026, 00:27:37*