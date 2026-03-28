#演算法 
深度優先搜尋是一種==遞迴遍歷所有路徑==的演算法，經常用於圖（Graph）資料結構，從頂點開始探索遍歷所有可能的路徑。
+ 為了避免無窮遞迴已經遍歷過的路徑，會使用陣列（array）儲存已==光顧過==節點
+ 為了有效率地找出未探索的路徑，會使用堆疊（stack） 記錄當前探索路徑，以便在無法繼續深入時能回溯到上一個節點，繼續探索該節點==其他未被光顧過==的路徑

### 以下是圖象化與邏輯講解
給一張圖型（地圖）給系統探索
![[Pasted image 20260224010813.png]]
1. 建立一個空陣列與空堆疊，分別用來儲存光顧過的節點與當前路徑
	![[Pasted image 20260224010937.png]]
2. 從頂點0開始探索，陣列標記頂點0光顧過，並且堆疊儲存頂點0
	![[Pasted image 20260224011123.png]]
3. 探索第一條路徑 - 頂點0前往節點1，並標記光顧與儲存節點1
	![[Pasted image 20260224011221.png]]
4. 探索第二條路徑 - 節點1前往節點2，並標記光顧與儲存節點2
	![[Pasted image 20260224011315.png]]
5. 探索第三條路徑 - 節點2前往節點3，並標記光顧與儲存節點3
	![[Pasted image 20260224011351.png]]
6. 此時堆疊空間已滿，因為節點3沒有其他未探索的路徑可以走了，所以要根據堆疊特性（後進先出）回溯到節點2
	![[Pasted image 20260224011541.png]]
7. 探索第四條路徑 - 節點2前往節點4，因為節點4未被紀錄到陣列中
	![[Pasted image 20260224011641.png]]
8. 根據堆疊儲存的當前探索路徑，回溯至頂點0
	![[Pasted image 20260224011746.png]]
<span>圖片資料來源：https://www.geeksforgeeks.org/dsa/depth-first-search-or-dfs-for-a-graph/</span>

### 轉換成程式碼
```python
def dfsRec(adj, visited, s, res):
    visited[s] = True
    res.append(s)
    # 遞迴光顧所有未光顧過的鄰近節點
    for i in adj[s]:
        if not visited[i]:
            dfsRec(adj, visited, i, res)

def dfs(adj):
    visited = [False] * len(adj)
    res = []
    #能有效光顧所有節點，包含那些未連接的節點
    for i in range(len(adj)):  
		if not visited[i]:  
			dfsRec(adj, visited, i, res)
    return res
    
def addEdge(adj, u, v):
    adj[u].append(v)
    adj[v].append(u)

if __name__ == "__main__":
    V = 5
    adj = []
    
    # 製作圖Graph
    for i in range(V):
        adj.append([])
        
    addEdge(adj, 1, 2)
    addEdge(adj, 1, 0)
    addEdge(adj, 2, 0)
    addEdge(adj, 2, 3)
    addEdge(adj, 2, 4)

    # 開始探索，此時的input為adj[][] = [[1, 2], [0, 2], [0, 1, 3, 4], [2], [2]]
    # 此input代表著這圖為無向圖
    res = dfs(adj)

    for node in res:
        print(node, end=" ")
```
### 複雜度
+ 時間複雜度為節點總數（Ｖ）與路徑總數（Ｅ）的總和，即是Ｏ（Ｖ＋Ｅ）
	+ 因為每個節點只會進入陣列一次，而路徑雖然會被走兩次但仍然是線性級別
+ 空間複雜度也是O（Ｖ＋Ｅ），因為V代表陣列的尺寸，E代表堆疊的深度 

### 延伸應用的演算法
+ 連通分量
+ 拓樸排序
+ 強連通分量
+ 最短路徑（未加權 BFS）