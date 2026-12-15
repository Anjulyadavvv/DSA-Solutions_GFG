## 01. Add Number Linked Lists

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/add-two-numbers-represented-by-linked-lists/1)

### Problem Description

**Task:** You are given the head of two singly linked lists head1 and head2 representing two non-negative integers. You need to return the head of the linked list representing the sum of these two numbers.Note: There can be leading zeros in the input lists, but there should not be any leading zeros in the output list.Examples:Input: Output: 1 - > 1 - > 2 - > 2

#### Examples

##### Example 1

- **Explanation:** Given numbers are 123 and 999. There sum is 1122. Input: Output: 7 - > 0 Explanation: Given numbers are 63 and 7. There sum is 70.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-15 12:47:12
- **Status:** Correct
- **Marks:** 4

```cpp
/*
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
  //reverse a ll
  Node*reverse(Node*curr, Node*prev)
  {
      if(curr==NULL)
      {
          return prev;
      }
      Node*fut=curr->next;
      curr->next=prev;
      
      return reverse(fut,curr);
  }
    Node* addTwoLists(Node* head1, Node* head2) {
        // code here
       //reverse first 
       head1=reverse(head1,NULL);
       head2=reverse(head2,NULL);
      // now we have them reversed 
      Node*curr1=head1, *curr2=head2;
      //creating dummy node to begin with ans LL
      Node* head=new Node(0);
      Node*tail=head;
      int carry=0;
      while(curr1&&curr2)
      {
          int sum=curr1->data+curr2->data+carry;
          tail->next=new Node(sum%10);
          tail=tail->next;
          curr1=curr1->next;
          curr2=curr2->next;
          carry=sum/10;
      }
      //if in case any of list remains 
      while(curr1)
      {
          int sum=curr1->data+carry;
          tail->next=new Node(sum%10);
          tail=tail->next;
          curr1=curr1->next;
          carry=sum/10;
      }
       while(curr2)
      {
          int sum=curr2->data+carry;
          tail->next=new Node(sum%10);
            tail=tail->next;
          curr2=curr2->next;
          carry=sum/10;
      }
      // if carry remains
      while(carry)
      {
          
          tail->next=new Node(carry%10);
          tail=tail->next;
          carry/=10;
      }
     //reverse obtained ll
  //remove dummy node now;
  Node*temp=head;
  head=head->next;
  delete temp;
  head=reverse(head,NULL);
  // now we have correct reversed LL
  // but what if ll is 0->0->0->5->4->3->2
  // we have to remove leading 0s
  while(head &&head->data==0&&head->next)
  {
      Node *temp=head;
      head=head->next;
      delete temp;
  }
   
     return head;
        
    }
};
```

*Generated on: 15/12/2026, 12:47:58*