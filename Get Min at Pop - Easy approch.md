## 01. Get Min at Pop - Easy approch

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/get-min-at-pop/1)

### Problem Description

**Task:** Given an integer array arr[]. You need to first push the elements of the array into a stack and then print minimum in the stack at each pop until stack becomes empty.Examples:Input: arr[] = [1, 2, 3, 4, 5]

#### Examples

##### Example 1

- **Output:**
```text
[1, 1, 1, 1, 1] After pushing elements to the stack, the stack will be "top - > 5, 4, 3, 2, 1". Now, start popping elements from the stack popping 5: min in the stack is 1.popped 5 popping 4: min in the stack is 1. popped 4 popping 3: min in the stack is 1. popped 3 popping 2: min in the stack is 1. popped 2 popping 1: min in the stack is 1. popped 1
```

##### Example 2

- **Input:**
```text
arr[] = [1, 6, 43, 1, 2, 0, 5]
```
- **Output:**
```text
[0, 0, 1, 1, 1, 1, 1] After pushing the elements to the stack, the stack will be 5- > 0- > 2- > 1- > 43- > 6- > 1. Now, poping the elements from the stack: popping 5: min in the stack is 0. popped 5 popping 0: min in the stack is 0. popped 0 popping 2: min in the stack is 1. popped 2 popping 1: min in the stack is 1. popped 1 popping 43: min in the stack is 1. popped 43 popping 6: min in the stack is 1. popped 6 popping 1: min in the stack is 1. popped 1.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-23 12:09:02
- **Status:** Correct
- **Marks:** 4

```cpp
stack<int> _push(int arr[], int n) {
    // code here
    stack<int>s1;
    for(int i=0;i<n;i++)
    {
        if(s1.empty())
        {
            s1.push(arr[i]);
        }
        else
        {
            s1.push(min(arr[i],s1.top()));
        }
        
    }
    return s1;
}

// Function to print minimum value in stack each time while popping.
void _getMinAtPop(stack<int> s) {
    
    // code here
    while(!s.empty())
    {
       cout<< s.top()<<" ";
       s.pop();
    }
}
```

*Generated on: 23/12/2026, 12:09:32*