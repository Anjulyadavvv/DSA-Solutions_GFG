## 01. Get Min from Stack

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/get-minimum-element-from-stack/1)

### Problem Description

**Task:** Implement a class SpecialStack that supports following operations:push(x) – Insert an integer x into the stack.pop() – Remove the top element from the stack.peek() – Return the top element from the stack. If the stack is empty, return -1.getMin() – Retrieve the minimum element from the stack in O(1) time. If the stack is empty, return -1.isEmpty() – Return true if stack is empty, else falseThere will be a sequence of queries queries[][]. The queries are represented in numeric form:1 x : Call push(x)2: Call pop()3: Call peek()4: Call getMin()5: Call isEmpty()The driver code will process the queries, call the corresponding functions, and print the outputs of peek(), getMin(), isEmpty() operations.You only need to implement the above five functions.Examples:Input: queries[][] = [[1, 2], [1, 3], [3], [2], [4], [1, 1], [4]]

#### Examples

##### Example 1

- **Output:**
```text
[-1, -1, true, 7] peek(): Stack is empty, returns -1 getMin(): Stack is empty, returns -1 isEmpty(): true push(7): Stack is [7] getMin(): Minimum element is 7
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-28 12:02:20
- **Status:** Correct
- **Marks:** 4

```cpp
class SpecialStack {
     stack<int>s1;
        stack<int>s2;
  public:
    SpecialStack() {
        // Define Stack
       
    }

    void push(int x) {
        // Add an element to the top of Stack
        if(s1.empty())
        {
            s1.push(x);
            s2.push(x);
        }
        else
        {
            s1.push(x);
            s2.push(min(x,s2.top()));
        }
    }

    void pop() {
        // Remove the top element from the Stack
        if(s1.empty())
        {
            return ;
        }
       
            int element=s1.top();
            s1.pop();
            s2.pop();
       
       
    }

    int peek() {
        // Returns top element of the Stack
        if(!s1.empty())
        return s1.top();
        
        else return -1;
    }

    bool isEmpty() {
        // Check if stack is empty
        if(s1.empty())
        {
            return 1;
        }
        return 0;
    }

    int getMin() {
        // Finds minimum element of Stack
        if(s1.empty())
        return -1;
        
        else 
        return s2.top();
    }
};
```

*Generated on: 28/12/2026, 12:02:56*