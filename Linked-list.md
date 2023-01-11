1. Intersection of Two Linked Lists (Compare with instance of node) 
**Output:** Intersected at '8'
![image](https://user-images.githubusercontent.com/27412101/211721987-1d04037c-b584-4d64-8f8a-8dbbdde9807b.png)

    `public class Solution {`
        `public ListNode getIntersectionNode(ListNode headA, ListNode headB) {`
            `HashMap<ListNode, Integer> sh = new HashMap<ListNode, Integer>();`
            `ListNode curA = headA;`
            `ListNode  curB = headB;`
            `ListNode result = null;`
            `while(curA.next != null){ // O(A)`
                `sh.put(curA, curA.val);`
                `curA = curA.next;`
            `}`
            `while(curB.next != null){ // O(B)`
                `if(sh.containsKey(curB)){`
                    `return curB;`
                `}`
                `curB = curB.next;`
            `}`
            `return result; `
        `}`
    `}`
