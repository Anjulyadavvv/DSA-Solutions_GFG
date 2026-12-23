## 01. Bracket Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-bracket-number4058/1)

### Problem Description

**Task:** Given a string s, the task is to find the bracket numbers, i.e., for each bracket in s, return i if the bracket is the i^th opening or closing bracket to appear in the string. Note : s contains lowercase English alphabets, and '(', ')' characters at any index, the number of opening brackets is greater than or equal to closing brackets Examples:Input: s = "(aa(bdc))p(dee)"

#### Examples

##### Example 1

- **Output:**
```text
1 2 3 4 4 5
```
- **Explanation:** The highlighted brackets in the given string (((()( are assigned the numbers as: 1 2 3 4 4 5

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(|s|)
- **Expected Auxiliary Space Complexity:** O(|s|)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-23 11:44:06
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> bracketNumbers(string &s) {
        // code here
        stack<int>s1;
        int count=0;
        vector<int>ans;
        for(int i=0;i<s.length();i++)
        {
            if(s[i]=='(')
            {
                count++;
                s1.push(count);
                ans.push_back(count);
            }
            else if(s[i]==')')
            {
                ans.push_back(s1.top());
                s1.pop();
            }
          
        }
        return ans;
        
    }
};
```

*Generated on: 23/12/2026, 11:44:35*