## 01. Clone LL with Next and Random

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/clone-a-linked-list-with-next-and-random-pointer/1)

### Problem Description

**Task:** Given a special linked list with n nodes where each node has two pointers a next pointer that points to the next node of the singly linked list, and a random pointer that points to the random node of the linked list.
Construct a copy of this linked list. The copy should consist of the same number of new nodes, where each new node has the value corresponding to its original node.
Both the next and random pointer of the new nodes should point to new nodes in the copied list, such that it also represent the same list structure.
None of the pointers in the new list should point to nodes in the original list and original linked list should remain unchanged.
Return the head of the copied linked list.Each node of the linked list is represented as a pair of [val, random_index] where:
val represents node.data.
random_index (1-based index) represents the index of the node that the random pointer of the current node points to, or NULL if it does not point to any node.

#### Examples

##### Example 1

- **Input:**
```text
head = [[1, 3], [3, 3], [5, NULL], [9, 3]] Output: [[1, 3], [3, 3], [5, NULL], [9, 3]] Node 1 points to Node 3 as its NEXT and Node 5 as its RANDOM. Node 3 points to Node 5 as its NEXT and Node 5 as its RANDOM. Node 5 points to Node 9 as its NEXT and NULL as its RANDOM. Node 9 points to NULL as its NEXT and Node 5 as its RANDOM.
```

##### Example 2

- **Input:**
```text
head = [[1, 3], [2, 1], [3, 5], [4, 3], [5, 2]] Output: [[1, 3], [2, 1], [3, 5], [4, 3], [5, 2]] Node 1 points to Node 2 as its NEXT and Node 3 as its RANDOM. Node 2 points to Node 3 as its NEXT and Node 1 as its RANDOM. Node 3 points to Node 4 as its NEXT and Node 5 as its RANDOM. Node 4 points to Node 5 as its NEXT and Node 3 as its RANDOM. Node 5 points to NULL as its NEXT and Node 2 as its RANDOM.
```

##### Example 3

- **Input:**
```text
head = [[7, NULL], [7, NULL]]Output: head = [[7, NULL], [7, NULL]] Node 7 points to Node 7 as its NEXT and NULL as its RANDOM. Node 7 points to NULL as its NEXT and NULL as its RANDOM.
```

#### Constraints

- **1.** `1 ≤ n ≤ 1000 ≤ node- > data ≤ 1000`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-18 12:39:08
- **Status:** Correct
- **Marks:** 8

```cpp
/* Structure of Linked List Node
class Node {
  public:
    int data;
    Node* next;
    Node* random;

    Node(int x) {
        data = x;
        next = random = nullptr;
    }
};*/

class Solution {
  public:
  Node* Find(Node*head, Node*head1,Node*x)
  {
      if(x==NULL)
      return NULL;
      
      while(head!=x)
      {
          head=head->next;
          head1=head1->next;
      }
      return head1;
  }
    Node* cloneLinkedList(Node* head) {
        // code here
        Node *head1=new Node(0);
        Node* temp=head;
        Node*temp1=head1;
        while(temp)
        {
            temp1->next=new Node(temp->data);
            temp1=temp1->next;
            temp=temp->next;
        }
        temp1=head1;
        head1=head1->next;
        delete temp1;
        temp1=head1;
        temp=head;
        while (temp)
        {
            temp1->random=Find(head,head1,temp->random);
            temp1=temp1->next;
            temp=temp->next;
        }
        return head1;
        
    }
};
```

*Generated on: 18/12/2026, 12:39:36*
