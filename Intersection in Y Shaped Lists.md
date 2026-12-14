## 01. Intersection in Y Shaped Lists

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/intersection-point-in-y-shapped-linked-lists/1)

### Problem Description

**Task:** Given the heads of two non-empty singly linked lists, head1 and head2, return the node where the two linked lists intersect. If the two lists do not intersect, return null.Note: The custom input contains a non-empty singly linked list common. Initially, head1 and head2 do not share any node. The last node of each list is then connected to the head of common, creating an intersection at the first node of common. If common is empty, the two lists do not intersect at all.Examples:Input: head1 = 10 - > 15 - > 30, head2 = 3 - > 6 - > 9 - > 15 - > 30

#### Examples

##### Example 1

- **Output:**
```text
15
```
- **Explanation:** From the image, it is clear that the common part is 1 - > 8 - > 5, and its starting node is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-15 00:44:03
- **Status:** Correct
- **Marks:** 4

```cpp
/* Structure of a Linked List node
class Node {
public:
    int data;
    Node* next;

    Node(int x) {
        data = x;
        next = nullptr;
    }
};*/

class Solution {
  public:
    Node* intersectPoint(Node* head1, Node* head2) {
        //  code here
        //count nodes;
        Node*curr1=head1;
        Node*curr2=head2;
        int count1=0, count2=0;
        while(curr1)
        {
            count1++;
            curr1=curr1->next;
        }
        while(curr2)
        {
            count2++;
            curr2=curr2->next;
        }
        // now we have to place them in same level means remove extra nodes from one side 
        curr1=head1, curr2=head2;
        while(count1>count2)
        {
            count1--;
            curr1=curr1->next;
        }
        while(count2>count1)
        {
            count2--;
            curr2=curr2->next;
        }
        // now both are at equal dist from intersection point 
        while(curr1!=curr2)
        {
            curr1=curr1->next;
            curr2=curr2->next;
        }
        if(curr1==NULL)
        {
            return NULL;
        }
        return curr1;
    }
};
```

*Generated on: 15/12/2026, 00:48:40*