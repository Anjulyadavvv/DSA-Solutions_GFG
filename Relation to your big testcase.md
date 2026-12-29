## 01. Relation to your big testcase

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-of-minimum-for-every-window-size3453/1)

### Problem Description

**Task:** Given an integer array arr[], find the maximum of minimum values for every window size k where 1≤ k ≤ arr.size().
For each window size k, consider all contiguous subarrays of length k, determine the minimum element in each subarray, and then take the maximum among all these minimums.
Return the results as an array, where the element at index i represents the answer for window size i+1.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [10, 20, 30, 50, 10, 70, 30]
```
- **Output:**
```text
[70, 30, 20, 10, 10, 10, 10]
```
- **Explanation:** Window size 1: minimums are [10, 20, 30, 50, 10, 70, 30], maximum of minimums is 70.Window size 2: minimums are [10, 20, 30, 10, 10, 30], maximum of minimums is 30.Window size 3: minimums are [10, 20, 10, 10, 10], maximum of minimums is 20.Window size 4–7: minimums are [10, 10, 10, 10], maximum of minimums is 10.

##### Example 2

- **Input:**
```text
arr[] = [10, 20, 30]
```
- **Output:**
```text
[30, 20, 10]
```
- **Explanation:** Window size 1: minimums of [10], [20], [30], maximum of minimums is 30.Window size 2: minimums of [10, 20], [20,30], maximum of minimums is 20.Window size 3: minimums of [10,20,30], maximum of minimums is 10.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-29 12:42:52
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> maxOfMins(vector<int>& arr) {
        //  code here
        int n=arr.size();
        vector<int>ans(n,0);
        stack<int>s;
        for(int i=0;i<n;i++)
        {
            //next smallest right 
            while(!s.empty()&&arr[s.top()]>arr[i])
            {
                int index=s.top();
                s.pop();
             if(s.empty())
             {
                 int range =i;//i-(-1)-1
                 ans[range-1]=max(ans[range-1],arr[index]);
             }
             else
             {
                 int range=i-s.top()-1;
                 ans[range-1]=max(ans[range-1],arr[index]);
             }
                
            }
            s.push(i);
        }
        // for rem stack element 
        while(!s.empty())
        {
            int index=s.top();
            s.pop();
            if(s.empty())
            {
                int range =n;
                ans[range-1]=max(ans[range-1],arr[index]);
            }
            else
            {
                int range =n-s.top()-1;
                ans[range-1]=max(ans[range-1],arr[index]);
            }
        }
        //till now most of values are updated 
        // rem index that are not updated 
        for(int i=n-2;i>=0;i--)
        {
            ans[i]=max(ans[i],ans[i+1]);
        }
        return ans;
    }
    
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-29 12:40:20
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
    vector<int> maxOfMins(vector<int>& arr) {
        //  code here
        int n=arr.size();
        vector<int>ans(n,0);
        stack<int>s;
        for(int i=0;i<n;i++)
        {
            while(!s.empty()&&arr[s.top()]>arr[i])
            {
                int index=s.top();
                s.pop();
             if(s.empty())
             {
                 int range =i;//i-(-1)-1
                 ans[range-1]=max(ans[range-1],arr[index]);
             }
             else
             {
                 int range=i-s.top()-1;
                 ans[range-1]=max(ans[range-1],arr[index]);
             }
                
            }
            s.push(i);
        }
        // for rem stack element 
        while(!s.empty())
        {
            int index=s.top();
            s.pop();
            if(s.empty())
            {
                int range =n;
                ans[range-1]=max(ans[range-1],arr[index]);
            }
            else
            {
                int range =n-s.top()-1;
                ans[range-1]=max(ans[range-1],arr[index]);
            }
        }
        //till now most of values are updated 
        // rem index that are not updated 
        for(int i=n-2;i>=0;i--)
        {
            ans[i]=max(ans[i],ans[i+1]);
        }
        return ans;
    }
    
};
```

*Generated on: 29/12/2026, 12:43:46*