## 01. Cycle Length in Linked List

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-length-of-loop/1)

### Problem Description

**Task:** Given the head of a linked list. A linked list contains a cycle if its last node is connected to a previous node. If the given list contains a cycle, return the length of the cycle. Otherwise, return 0.

> **Note:** Internally, the driver code uses an integer x to represent the position (1-based indexing) of the node to which the last node is connected. If x = 0, it means last node points to null which indicating there is no loop.

#### Examples

##### Example 1

- **Output:**
```text
4
```
- **Explanation:** There exists a loop in the linked list 2 - > 3 - > 4 - > 5, the length of the loop is 4.

##### Example 2

- **Output:**
```text
3
```
- **Explanation:** There exists a loop in the linked list 19 - > 33 - > 10, the length of loop is 3.

##### Example 3

- **Input:**
```text
Output: 0
```
- **Explanation:** There is no loop.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-14 00:07:58
- **Status:** Correct
- **Marks:** 4

```cpp
/* Structure of Linked List Node
class Node {
 public:
    int data;
    Node *next;
    Node(int x) {
        data = x;
        next = nullptr;
    }
};*/

class Solution {
  public:
    int lengthOfLoop(Node *head) {
        // code here
        //deetect loop
        Node*slow=head;
        Node*fast=head;
        while(fast &&fast->next)
        {
            slow=slow->next;
            fast =fast->next->next;
            
            if(slow==fast)
            {
                break;
            }
          
        }
        // if loop doesnt exist
        if(fast==NULL||fast->next==NULL)
        {
            return 0;
        }
        int count=1;
        slow=slow->next;
    while(slow!=fast)// for this comdition we have to first change slow as now they both are at same node
    {
        count++;
        slow=slow->next;
    }
    return count;
    }
};
```

*Generated on: 14/12/2026, 00:08:26*