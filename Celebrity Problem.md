## 01. Celebrity Problem

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/the-celebrity-problem/1)

### Problem Description

**Task:** Consider a party being organized by some people. A celebrity is a person who is known to all but does not know anyone at the party. A square matrix mat[][] is used to represent people at the party such that if an element of row i and column j is set to 1 it means i^th person knows j^th person.You need to return index of the celebrity in the party.If the celebrity does not exist, return -1.Note: Follow 0-based indexing.Examples:Input: mat[][] = [[1, 1, 0], [0, 1, 0], [0, 1, 1]]

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** Since both the people at the party know each other. Hence none of them is a celebrity person.Input: mat[][] = [[1]]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-28 01:28:47
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int celebrity(vector<vector<int>>& mat) {
        // code here
     //optimized one O(n)
     stack<int>s1;
     int n=mat.size();
     // push persons/ index in stack
     for(int i=n-1;i>=0;i--)
     {
         s1.push(i);
     }
     // check 
     while(s1.size()>1)
     {
         int first=s1.top();
         s1.pop();
         int sec=s1.top();
         s1.pop();
         if(mat[first][sec]==0&&mat[sec][first]==1)
         {
             s1.push(first);
         }
         else if(mat[first][sec]==1&&mat[sec][first]==0)
         {
             s1.push(sec);
         }
         
     }
     if(s1.empty())
     {
         return -1;
     }
     // rechecking 
    //  cross verify like cleberity row ka sum =0 and col=n-1
    int num=s1.top();
    int rowSum=0;
    int colSum=0;
    for(int i=0;i<n;i++)
    {
        rowSum=rowSum+mat[num][i];
        colSum=colSum+mat[i][num];
    }
    return rowSum==1&&colSum==(n) ? num:-1;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-27 19:06:41
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int celebrity(vector<vector<int>>& mat) {
        // code here
        int n=mat.size();
        for(int i=0;i<n;i++)
        {
            bool flag =true;
            for(int j=0;j<n;j++)
            {
                //clebrity should not know anyone
                if(i!=j)
                {
                    if(mat[i][j]==1)
                    {
                        flag=false;
                        break;
                    }
                }
                // every one shoul know celebrity
                if(mat[j][i]==0)
                {
                    flag=false;
                    break;
                }
            }
            
        
        if(flag==true)
        {
            return i;
        }
        }
        return -1;
    }
};
```

*Generated on: 28/12/2026, 01:29:37*