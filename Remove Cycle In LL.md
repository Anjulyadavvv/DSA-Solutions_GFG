## 01. Remove Cycle In LL

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/remove-loop-in-linked-list/1)

### Problem Description

**Task:** Given the head of a singly linked list. A cycle exists if the last node points back to a previous node, forming a loop. Remove the loop from the linked list if it exists.Internally, the driver code uses a variable x (1-based indexing) to represent the position of the node to which the last node is connected.The driver code will print "true" if the linked list is correctly modified, otherwise it will print "false".Examples:Input:Output: true

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The linked list contains a loop that begins at node x = 1. After removing the loop, the driver code prints true.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-14 13:33:06
- **Status:** Correct
- **Marks:** 0

```cpp
/* Structure of Linked List Node
class Node {
  public:
    int data;
    Node* next;

    Node(int val) {
        data = val;
        next = nullptr;
    }
};
*/
class Solution {
  public:
    void removeLoop(Node* head) {
        // code here
        Node* slow=head;
        Node*fast=head;
        //detect cycle
        while(fast&&fast->next)
        {
            slow=slow->next;
            fast=fast->next->next;
            if(slow==fast)
            break;
        }
        //if loop doesnt exist
        if(fast==NULL||fast->next==NULL)
        return;
        //if loop exists and slow and fast are at same node inside loop
        //count no. of nodes in loop
        slow=fast->next;
       int count=1;
        while(slow!=fast)
        {
            count++;
            slow=slow->next;
        }
        //we have count
    
        // find startting of loop
        slow=head;
        while(slow!=fast)
        {
            slow=slow->next;
            fast=fast->next;
        }
        //got starting of loop
        
        // break loop
        while(slow->next!=fast)
        {
            slow=slow->next;
        }
        
        slow->next=NULL;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-14 12:31:59
- **Status:** Correct
- **Marks:** 4

```cpp
/* Structure of Linked List Node
class Node {
  public:
    int data;
    Node* next;

    Node(int val) {
        data = val;
        next = nullptr;
    }
};
*/
class Solution {
  public:
    void removeLoop(Node* head) {
        // code here
        Node*slow=head;
        Node*fast=head;
        //detect
        while(fast && fast->next)
        {
            slow=slow->next;
            fast=fast->next->next;
            
            // when reach break iteration
            if(slow==fast)
            {
                break;
            }
        }
        if(fast==NULL || fast->next==NULL)
        {
            return ;
        }
        //if loop is found;
        //find strting of loop 
        slow=head;
        while(slow!=fast)
        {
            slow=slow->next;
            fast=fast->next;
        }
        //now they both reach at same starting node we just had to break previos nodes Next
        
        // disconnect
        while(slow->next!=fast)
        {
            slow=slow->next;
        }
        slow->next=NULL;
        
    }
};
```

*Generated on: 14/12/2026, 13:33:45*
