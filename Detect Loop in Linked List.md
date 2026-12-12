## 01. Detect Loop in Linked List

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/detect-loop-in-linked-list/1)

### Problem Description

**Task:** Given a singly linked list, find if the given linked list contains a loop or not. A loop exists in a linked list if the next pointer of the last node points to any other node in the list (including itself), rather than being null.Note: Internally, pos(1 based index) is used to denote the position of the node that tail's next pointer is connected to. If pos = 0, it means the last node points to null. Note that pos is not passed as a parameter.Examples:Input: pos = 2, Output: true

#### Examples

##### Example 1

- **Explanation:** There exists a loop as last node is connected back to the first node.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (C++)

- **Submitted:** 2026-12-13 01:16:53
- **Status:** Correct
- **Marks:** 0

```cpp
/* Linked List Node Structure
class Node {
   public:
    int data;
    Node *next;

    Node(int x) {
        data = x;
        next = nullptr;
    }
} */
// using slow and Fast pointer

class Solution {
  public:
    bool detectLoop(Node* head) {
        // code here
        Node* slow=head;
        Node*fast=head;
        while(fast&&fast->next)
        {
            slow=slow->next;
            fast=fast->next->next;
            
            if(slow==fast)
            {
                return 1;
            }
        }
        return 0;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-12-13 01:02:49
- **Status:** Correct
- **Marks:** 0

```cpp
/* Linked List Node Structure
class Node {
   public:
    int data;
    Node *next;

    Node(int x) {
        data = x;
        next = nullptr;
    }
} */

class Solution {
  public:
//   bool check(vector<Node*>&visited,Node*curr)
//   {
//       for(int i=0;i<visited.size();i++)
//       {
//           if(curr==visited[i])
//           {
//               return 1;
//           }
//       }
//       return 0;
//   }
    bool detectLoop(Node* head) {
        // code here
        Node*curr=head;
        //vector to store address
       unordered_map<Node*,bool>visited;
        while(curr)
        {
            if(visited[curr]==1)// why equating one bcz if value exist nhi krti
            //unordered map me to 0 ata hai means map me agar v[1] nhi hai kuch to 0
            // similar here visited[curr]==1 used to check if value is already present or not
            return 1;
            
            visited[curr]=1;
            curr=curr->next;
        }
        return 0;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-12-13 00:59:06
- **Status:** Correct
- **Marks:** 4

```cpp
/* Linked List Node Structure
class Node {
   public:
    int data;
    Node *next;

    Node(int x) {
        data = x;
        next = nullptr;
    }
} */

class Solution {
  public:
//   bool check(vector<Node*>&visited,Node*curr)
//   {
//       for(int i=0;i<visited.size();i++)
//       {
//           if(curr==visited[i])
//           {
//               return 1;
//           }
//       }
//       return 0;
//   }
    bool detectLoop(Node* head) {
        // code here
        Node*curr=head;
        //vector to store address
       unordered_map<Node*,bool>visited;
        while(curr)
        {
            if(visited[curr]==1)
            return 1;
            
            visited[curr]=1;
            curr=curr->next;
        }
        return 0;
    }
};
```

*Generated on: 13/12/2026, 01:17:08*