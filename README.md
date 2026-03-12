# Data-structure-practical-program-14class Solution {
public:
    bool detectLoop(Node* head) {
        Node* slow = head;
        Node* fast = head;

        while(fast != NULL && fast->next != NULL) {
            slow = slow->next;          // move 1 step
            fast = fast->next->next;    // move 2 steps

            if(slow == fast) {
                return true;   // loop detected
            }
        }

        return false; // no loop
    }
};
