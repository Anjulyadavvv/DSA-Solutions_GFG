## 01. Two Stacks in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/implement-two-stacks-in-an-array/1)

### Problem Description

**Task:** Given an array of a fixed size. Efficiently implement two stacks in this single array.The following operations must be supported:(i) twoStacks : Initialize the data structures and variables to be used to implement 2 stacks in one array.(ii) push1(x) : pushes element into the first stack.(iii) push2(x) : pushes element into the second stack.(iv) pop1() : pops an element from the first stack and returns the popped element. If the first stack is empty, it should return -1.(v) pop2() : pops an element from the second stack and returns the popped element. If the second stack is empty, it should return -1.There will be a sequence of queries arr[][], where each query represents an operation on one of the two stacks.Each query is represented as an array of integers and can be of one of the following four types:[1, 1, x] – Push the integer x into Stack 1.[1, 2] – Pop an element from Stack 1 and print the popped element.[2, 1, x] – Push the integer x into Stack 2.[2, 2] – Pop an element from Stack 2 and print the popped element.The driver code will process the queries, call the corresponding functions, and print the outputs. You only need to implement the above functions.Examples:Input: arr[][] = [[1, 1, 2], [1, 1, 3], [2, 1, 4], [1, 2], [2, 2], [2, 2]]Output: [3, 4, -1]Explanation:[1, 1, 2]: Push 2 into Stack 1. Stack 1 becomes [2].[1, 1, 3]: Push 3 into Stack 1. Stack 1 becomes [2, 3].[2, 1, 4]: Push 4 into Stack 2. Stack 2 becomes [4].[1, 2]: Pop an element from Stack 1. The popped element is 3, and Stack 1 becomes [2].[2, 2]: Pop an element from Stack 2. The popped element is 4, and Stack 2 becomes empty.[2, 2]: Stack 2 is empty, so -1 is returned.Input: arr[][] = [[1, 1, 1], [2, 1, 2], [1, 2], [1, 1, 3], [1, 2], [1, 2]]Output: [1, 3, -1]Explanation:[1, 1, 1]: Push 1 into Stack 1. Stack 1 becomes [1].[2, 1, 2]: Push 2 into Stack 2. Stack 2 becomes [2].[1, 2]: Pop an element from Stack 1. The popped element is 1, and Stack 1 becomes empty.[1, 1, 3]: Push 3 into Stack 1. Stack 1 becomes [3].[1, 2]: Pop an element from Stack 1. The popped element is 3, and Stack 1 becomes empty.[1, 2]: Stack 1 is empty, so -1 is returned.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2027-01-01 00:54:22
- **Status:** Correct
- **Marks:** 4

```cpp
class twoStacks {
    int arr[100];
    int size = 100;
    int top1, top2;

  public:
    twoStacks() {
        // Initialize the top pointers of both stacks
        top1=-1;
        top2=100;
    }

    void push1(int x) {
        // Insert the given element at the top of the first stack
        if(top1+1==top2)
        return ;
        
        top1++;
        arr[top1]=x;
    }

    void push2(int x) {
        // Insert the given element at the top of the second stack
        if(top2-1==top1)
        return ;
        
        else 
        {
            top2--;
            arr[top2]=x;
        }
    }

    int pop1() {
        // Pop and return stack1's top, or -1 if empty
        if(top1==-1)
        {
            return -1;
        }
        int ans=arr[top1];
        top1--;
        return ans;
    }

    int pop2() {
        // Pop and return stack2's top, or -1 if empty
        if(top2==100)
        return -1;
        
       int ans=arr[top2];
       top2++;
        return ans;
    }
};
```

*Generated on: 01/01/2027, 00:56:34*