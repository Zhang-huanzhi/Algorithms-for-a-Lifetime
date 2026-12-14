https://atcoder.jp/contests/abc487/tasks/abc487_c

**C - 蜜瓜包 (Melonpan)**
时间限制: 2 sec / 内存限制: 1024 MiB
分值: 300 分

### 问题描述
有一个方形的蜜瓜包，其表面被划分为 $N$ 行 $N$ 列的网格。
从上往下第 $i$ 行、从左往右第 $j$ 列 $(1 \le i, j \le N)$ 的方格的硬度为 $A_{i,j}$。

高桥君从最左上角的方格开始吃蜜瓜包，每次吃 $1$ 个方格。但是，从第 $2$ 个起吃的方格，必须满足以下所有条件：
* 吃一个与前一次吃的方格有公共边、且尚未吃过的方格。
* 第偶数个吃的方格，其硬度（严格）小于前一次吃的方格。
* 第奇数个吃的方格，其硬度（严格）大于前一次吃的方格。

请计算直到吃掉最右下角的方格为止所吃方格数量（包括最右下角的方格本身）的最小可能值。
如果无法在满足条件的情况下吃掉最右下角的方格，请输出 $-1$。

### 约束条件
* $1 \le N \le 500$
* $1 \le A_{i,j} \le 10^6$
* 输入均为整数

### 输入
输入按以下格式从标准输入给出：
```text
N
A_{1,1} A_{1,2} … A_{1,N}
A_{2,1} A_{2,2} … A_{2,N}
⋮
A_{N,1} A_{N,2} … A_{N,N}
```

### 输出
输出直到吃掉最右下角的方格为止所吃方格数量的最小可能值。如果无法在满足条件的情况下吃掉最右下角的方格，请输出 $-1$。

---

### 样例输入 1
```text
3
7 5 1
6 5 1
8 3 3
```

### 样例输出 1
```text
7
```
蜜瓜包的硬度如左下图所示。
如果按照右下图所示的顺序吃蜜瓜包，吃 $7$ 个方格即可吃掉最右下角的方格。
此时，所吃方格的数量达到最小，因此输出 $7$。另外，蓝色箭头（所指）表示第偶数个吃的方格，红色箭头（所指）表示第奇数个吃的方格。

---

### 样例输入 2
```text
2
1 1
1 1
```

### 样例输出 2
```text
-1
```
请注意，不能吃与前一次吃的方格硬度相同的方格。


# AC Code 扩展状态BFS
``` python
import sys
from collections import deque


def main():

    n = int(sys.stdin.readline().strip())

    grip = []
    for _ in range(n):
        xrr = list(map(int, sys.stdin.readline().strip().split()))
        grip.append(xrr)

    # ? 这个就行有关系吗？每个格子的奇偶应该是固定的呀
    dist = [ [-1] * n for _ in range(n)]
    dist[0][0] = 1
    q = deque()
    q.append( (0, 0))
    directs = [(1, 0), (-1, 0), (0, 1), (0, -1)]

    while q:

        x, y = q.popleft()

        if x == n - 1 and y == n - 1:
            break

        state = False
        if (x + y) % 2 == 0:
            state = True
        else:
            state = False

        for dx, dy in directs:
            nx, ny = x + dx, y + dy

            if 0 <= nx < n and 0 <= ny < n and dist[nx][ny] == -1:
                if state:
                    if grip[nx][ny] < grip[x][y]:
                        dist[nx][ny] = dist[x][y] + 1
                        q.append((nx, ny))
                else:
                    if grip[nx][ny] > grip[x][y]:
                        dist[nx][ny] = dist[x][y] + 1
                        q.append((nx, ny))

    print(dist[n - 1][n - 1])
if __name__ == "__main__":
    main()
```

# AC Code 二分性质
``` python
import sys  
from collections import deque  
  
  
def main():  
  
    n = int(sys.stdin.readline().strip())  
  
    grip = []  
    for _ in range(n):  
        xrr = list(map(int, sys.stdin.readline().strip().split()))  
        grip.append(xrr)  
  
    # ? 这个就行有关系吗？每个格子的奇偶应该是固定的呀  
    dist = [ [-1] * n for _ in range(n)]  
    dist[0][0] = 1  
    q = deque()  
    q.append( (0, 0))  
    directs = [(1, 0), (-1, 0), (0, 1), (0, -1)]  
  
    while q:  
  
        r, c = q.popleft()  
  
        if r == n - 1 and c == n - 1:  
            print(dist[n - 1][n - 1])  
            return  
  
        is_white = ((r + c) % 2 == 0)  
        cur_val = grip[r][c]  
  
        for dr, dc in directs:  
            nr, nc = r + dr, c + dc  
  
            if 0 <= nr < n and 0 <= nc < n and dist[nr][nc] == -1:  
                next_val = grip[nr][nc]  
  
                if (is_white and cur_val > next_val) or (not is_white and cur_val < next_val):  
                    dist[nr][nc] = dist[r][c] + 1  
                    q.append((nr, nc))  
  
    print(-1)  
if __name__ == "__main__":  
    main()
```