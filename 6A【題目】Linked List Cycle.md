#題目 
https://leetcode.com/problems/linked-list-cycle
Given `head`, the head of a linked list, determine if the linked list has a cycle in it.
There is a cycle in a linked list if there is some node in the list that can be reached again by continuously following the `next` pointer. Internally, `pos` is used to denote the index of the node that tail's `next` pointer is connected to. **Note that `pos` is not passed as a parameter**.

Return `true` _if there is a cycle in the linked list_. Otherwise, return `false`.

# Understand
要判斷`head`是否為環狀結構，是回傳true，否回傳false
+ pos代表環入口的節點的索引值，不會傳入函式
+ Happy Case:
	```
	head = [3,2,0,-4], pos = 1
	```
+ Edge Case:

|Case|說明|預期結果|
|---|---|---|
|`head = null`|空 list|`false`|
|單一節點，無 next|`[1]`|`false`|
|單一節點，指向自己|`[1] -> [1]`|`true`|
|尾巴指向頭|整個 list 是環|`true`|
# Match
題目類型為: [[6鏈結串列Linked List|Linked List]] + [[7龜兔賽跑算法（Floyd's Tortoise & Hare）| 龜兔賽跑]]
# Plan
解題流程為
1. 若head 為 null，則回傳False
2. 初始化slow與fast皆指向head
3. 當fast != null 且 fast.next != null
	 + slow向前走一個節點
	 + fast向前走兩個節點
4. 當fast == slow，則回傳True
5. 若離開迴圈，則回傳False
用Happy Case 演練
初始：slow=3, fast=3
第1步：slow=2, fast=0
第2步：slow=0, fast=2     ← fast 繞了一圈回來
第3步：slow=-4, fast=-4   ← 相遇！回傳 true ✅
# Implement
```python
class ListNode:
	def __init__(self, x):
		self.val = x
        self.next = None
        
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        if head is None or head.next is None:
            return False
        slow = head
        fast = head
        
        while fast.next is not None and fast.next.next is not None:
            slow = slow.next
            fast = fast.next.next
            if slow == fast:
                return True
        return Falsev
```
# Review
**Edge Case 1：`head = null`**```
```
進入 if not head → 直接 return False ✅
```
**Edge Case 2：單一節點，指向自己 `[1 -> 1]`**
```python
slow=1, fast=1 
while: fast=1(非null), fast.next=1(非null) → 進入迴圈 
slow=1, fast=1 → slow == fast → return True ✅
```
# Evaluate
|項目|複雜度|說明|
|---|---|---|
|時間複雜度|**O(n)**|最多遍歷每個節點常數次|
|空間複雜度|**O(1)**|只用兩個指針，無額外空間|
其他解法比較

|解法|時間|空間|缺點|
|---|---|---|---|
|**Floyd（當前）**|O(n)|O(1)|最優解|
|HashSet 記錄走過的節點|O(n)|O(n)|空間較大|
