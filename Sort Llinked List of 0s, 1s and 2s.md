## 01. Sort Llinked List of 0s, 1s and 2s

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/given-a-linked-list-of-0s-1s-and-2s-sort-it/1)

### Problem Description

**Task:** Given a linked list where nodes can contain values 0s, 1s, and 2s only. Your task is to rearrange the list so that all 0s appear at the beginning, followed by all 1s, and all 2s are placed at the end.Examples:Input: head = 1 → 2 → 2 → 1 → 2 → 0 → 2 → 2 Output: 0 → 1 → 1 → 2 → 2 → 2 → 2 → 2Explanation: All the 0s are segregated to the left end of the linked list, 2s to the right end of the list, and 1s in between. The final list will be: Input: head = 2 → 2 → 0 → 1 Output: 0 → 1 → 2 → 2Explanation: After arranging all the 0s, 1s and 2s in the given format, the output will be:

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 12:35:57
- **Status:** Correct
- **Marks:** 0

```cpp
/* Node is defined as
  class Node {
  public:
    int data;
    Node* next;

    Node(int x) {
        data = x;
        next = nullptr;
    }
};
*/
class Solution {
  public:
    Node* segregate(Node* head) {
        // code here
        // count 0,1,2
        int count0=0,count1=0,count2=0;
        Node *curr=head;
        while(curr)
        {
            if(curr->data ==0)
            {
                count0++;
            }
            else if(curr->data==1)
            {
                count1++;
            }
            else
            {
                count2++;
            }
            curr=curr->next;
        }
        curr=head;
        while(count0--)
        {
            curr->data=0;
            curr=curr->next;
        }
        while(count1--)
        {
             curr->data=1;
             curr=curr->next;
        }
        while(count2--)
        {
            curr->data=2;
            curr=curr->next;
        }
        
    return head;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-11 12:35:44
- **Status:** Correct
- **Marks:** 4

```cpp
/* Node is defined as
  class Node {
  public:
    int data;
    Node* next;

    Node(int x) {
        data = x;
        next = nullptr;
    }
};
*/
class Solution {
  public:
    Node* segregate(Node* head) {
        // code here
        // count 0,1,2
        int count0=0,count1=0,count2=0;
        Node *curr=head;
        while(curr)
        {
            if(curr->data ==0)
            {
                count0++;
            }
            else if(curr->data==1)
            {
                count1++;
            }
            else
            {
                count2++;
            }
            curr=curr->next;
        }
        curr=head;
        while(count0--)
        {
            curr->data=0;
            curr=curr->next;
        }
        while(count1--)
        {
             curr->data=1;
             curr=curr->next;
        }
        while(count2--)
        {
            curr->data=2;
            curr=curr->next;
        }
        
    return head;
    }
};
```

*Generated on: 11/12/2026, 12:36:26*