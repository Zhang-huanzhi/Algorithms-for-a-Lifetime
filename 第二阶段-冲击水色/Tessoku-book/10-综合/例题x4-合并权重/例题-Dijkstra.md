https://atcoder.jp/contests/tessoku-book/tasks/tessoku_book_bu

---

**A73 - Marathon Route（马拉松路线）**
时间限制: 1 sec / 内存限制: 1024 MiB

分值: 1000 分

**注意**
根据书籍版本不同，书中的代码可能存在错误。请参考勘误表。

**问题描述**
ALGO 市有 $N$ 个十字路口和 $M$ 条道路。
第 $i$ 条道路双向连接十字路口 $A_i$ 和十字路口 $B_i$，长度为 $C_i$ 米。保证任意两个十字路口之间都可以通过若干条道路相互到达。此外，在满足 $D_i=1$ 的道路上，种有一棵树。

ALGO 市的市长次郎想要规划一条连接十字路口 $1$ 和十字路口 $N$ 的马拉松路线。他不想让参赛者太累，因此希望总距离尽可能短。同时，为了能让参赛者享受自然风光，在总距离相同的情况下，他希望路线上种植的树木数量尽可能多。请问可以规划出怎样的马拉松路线？

**约束条件**
* $2 \le N \le 8,000$
* $1 \le M \le 100,000$
* $1 \le C_i \le 100$
* 保证任意两个十字路口之间都可以通过若干条道路相互到达
* $1 \le A_i < B_i \le N$
* 若 $i \neq j$，则 $(A_i, B_i) \neq (A_j, B_j)$
* $D_i$ 为 $0$ 或 $1$

**输入**
输入从标准输入按以下格式给出：

$$N \quad M$$
$$A_1 \quad B_1 \quad C_1 \quad D_1$$
$$\vdots$$
$$A_M \quad B_M \quad C_M \quad D_M$$

**输出**
请输出马拉松路线的总距离和路线上的树木数量，中间用空格隔开。

**样例输入 1**
```
3 3
1 2 70 1
2 3 20 1
1 3 90 0
```

**样例输出 1**
```
90 2
```

# AC 合并权重
``` python
import heapq  
import sys  
  
def main():  
  
    n, m = map(int, sys.stdin.readline().strip().split())  
  
    k = 10000  
    adj = [ [] for _ in range(n + 1)]  
    for _ in range(m):  
        a, b, c, d = map(int, sys.stdin.readline().strip().split())  
  
        w = c * k - d  
        adj[a].append((b, w))  
        adj[b].append((a, w))  
  
    INF = 10 ** 18  
    dist = [INF] * (n + 1)  
    dist[1] = 0  
    pq = [(0, 1)]  
  
    while pq:  
        d, u = heapq.heappop(pq)  
  
        if d > dist[u]:  
            continue  
  
        if u == n:  
            break  
  
        for v, w in adj[u]:  
            nd = d + w  
            if nd < dist[v]:  
                dist[v] = nd  
                heapq.heappush(pq, (nd, v))  
  
    min_w = dist[n]  
    total_dist = (min_w + k - 1) // k  
    total_trees = total_dist * k - min_w  
  
    print(f"{total_dist} {total_trees}")  
  
if __name__ == "__main__":  
    main()
```

# AC 双关键字
``` python
import heapq  
import sys  
  
def main():  
  
    n, m = map(int, sys.stdin.readline().strip().split())  
  
    k = 10000  
    adj = [ [] for _ in range(n + 1)]  
    for _ in range(m):  
        a, b, c, d = map(int, sys.stdin.readline().strip().split())  
  
        adj[a].append((b, c, d))  
        adj[b].append((a, c, d))  
  
  
    INF = 10 ** 18  
    dist = [INF] * (n + 1)  
    trees = [-1] * (n + 1)  
  
    dist[1] = 0  
    trees[1] = 0  
  
    pq = [(0, 0, 1)]  
  
    while pq:  
        d, neg_t, u = heapq.heappop(pq)  
        t = -neg_t  
  
        if d > dist[u] or (d == dist[u] and t < trees[u]):  
            continue  
  
        if u == n:  
            break  
  
        for v, c, has_tree in adj[u]:  
            nd = d + c  
            nt = t + has_tree  
  
            if nd < dist[v] or (nd == dist[v] and nt > trees[v]):  
                dist[v] = nd  
                trees[v] = nt  
                heapq.heappush(pq, (nd, -nt, v))  
  
    print(f"{dist[n]} {trees[n]}")  
  
  
if __name__ == "__main__":  
    main()
```