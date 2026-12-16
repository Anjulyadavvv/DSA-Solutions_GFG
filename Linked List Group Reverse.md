## 01. Linked List Group Reverse

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-a-linked-list-in-groups-of-given-size/1)

### Problem Description

**Task:** Given a Singly linked list, reverse every k node in the linked list and return the head of the modified list. If the node count is not a multiple of k then the left-out nodes at the end, should be considered as a group and must be reversed.Examples:Input: head: 1 - > 2 - > 3 - > 4 - > 5 - > 6, k = 2Output: 2 - > 1 - > 4 - > 3 - > 6 - > 5Explanation: Linked List is reversed in a group of size k = 2.Input: head: 1 - > 2 - > 3 - > 4 - > 5 - > 6, k = 4,Output: 4 - > 3 - > 2 - > 1 - > 6 - > 5Explanation: Linked List is reversed in a group of size k = 4.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-17 00:56:50
- **Status:** Correct
- **Marks:** 8

```cpp
/* Structure of linked list Node
class Node {
  public:
    int data;
    Node* next;

    Node(int x){
        data = x;
        next = nullptr;
    }
};*/

class Solution {
  public:
    Node *reverseKGroup(Node *head, int k) {
        // code here
        Node*first=new Node(0);
        first->next=head;
        head=first;
        
        while(first->next)
        {
            Node*second=first->next;
            Node*prev=first;
            Node*curr=second;
            Node*front=curr;
            int x=k;
            while(x&&curr)
            {
                front=curr->next;
             curr->next=prev;
                prev=curr;
                curr=front;
                x--;
                
            }
            first->next=prev;
            second->next=curr;
            first=second;
            second=first->next;
            
        }
        first=head;
        head=head->next;
        delete first;
        return head;
    }
};
```

*Generated on: 17/12/2026, 00:57:19*