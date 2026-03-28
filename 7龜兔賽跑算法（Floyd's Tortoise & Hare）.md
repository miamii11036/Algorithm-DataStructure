#演算法 
在一個賽道中，烏龜與兔子同時在起點起跑，
+ 烏龜每次走1步
+ 兔子每次走2步
如果賽道為環狀，兔子一定會追上烏龜
如果賽道不是環狀，兔子一定會先到終點

---
# 應用
該演算法能用來
1. 偵測是否有環
2. 找出環的起點
3. 計算出環的長度
### 偵測是否有環
slow(烏龜)與fast(兔子)
+ 相遇，代表有環
+ 沒有相遇，代表沒有環
### 找出環的起點
假設
+ F = 從某一點到起點的距離
+ C = 環的長度
+ h = 相遇點距離起點的距離
```
烏龜走了 F + h 的距離
兔子走了 F + h + n*C 的距離 (n=兔子比烏龜多繞的圈數)

因為兔子的速度是烏龜的兩倍，所以
2(F + h) = F + h + n*C
2F + 2h = F + h + n*C
F + h = n*C
F = n*C -h
F = (n - 1)*C + (C - h)
```
#### 程式碼講解
```python
def detectCycle(head):
	# 步驟一，找到相遇點
	fast = head
	slow = head
	
	while fast and fast.next:
		fast = fast.next.next
		slow = slow.next
		
		if fast == slow:
			break
	else:
		return None # 沒有環
		
	# 此時slow位於相遇的點
	
	# 步驟二，找到環的起點
	pointer = head
	while pointer != slow:
		pointer = pointer.next
		slow = slow.next
	return pointer
```

#### 實際演練
head
 ↓
 1 -> 2 -> 3 -> 4 -> 5  ->  ->
            ↑                      ↓
			└── 7 <- 6  <-
假設環的入口為4

| 回合  | slow | fast |
| --- | ---- | ---- |
| 初始  | 1    | 1    |
| 1   | 2    | 3    |
| 2   | 3    | 5    |
| 3   | 4    | 7    |
| 4   | 5    | 5    |
**相遇點 = 節點 5**，此時 `h = 1`（5距離環入口4只有1步）

| 回合  | pointer | slow |
| --- | ------- | ---- |
| 初始  | 1       | 5    |
| 1   | 2       | 6    |
| 2   | 3       | 7    |
| 3   | 4       | 4    |
### 計算環的長度
相遇後，固定一個指針，讓另一個繼續走直到再次相遇，**走了幾步就是環長**
```python
def detectCycle(head):
	# 步驟一，找到相遇點
	fast = head
	slow = head
	
	while fast and fast.next:
		fast = fast.next.next
		slow = slow.next
		
		if fast == slow:
			break
	else:
		return None # 沒有環
		
	count = 1
	temp = slow.next
	while temp != slow:
		temp = temp.next
		count +=1
	return count
```
