https://atcoder.jp/contests/abc487/tasks/abc487_d

---

**D - Two stamps**

时间限制: 2 sec / 内存限制: 1024 MiB

分值：400 分

### 问题描述
有一个无限延伸的二维网格，每个格子用一对整数 $(r, c)$ 表示。具体来说，网格中存在唯一一个格子 $(0, 0)$，比格子 $(0, 0)$ 往下 $r$ 行且往右 $c$ 列的格子表示为 $(r, c)$。
其中，$r, c$ 也可以取负值；当 $r < 0$ 时表示比格子 $(0, 0)$ 往上 $-r$ 行，当 $c < 0$ 时表示往左 $-c$ 列。
最初，所有格子都被涂成白色。

此外，给出分别包含 $N$ 个和 $M$ 个整数对的集合：
$$S = \{(S_1^r, S_1^c), (S_2^r, S_2^c), \dots, (S_N^r, S_N^c)\}$$
$$T = \{(T_1^r, T_1^c), (T_2^r, T_2^c), \dots, (T_M^r, T_M^c)\}$$

高桥君最多可以进行 $2$ 次以下操作：
* 选择一对整数 $(k_r, k_c)$。
* 对于所有 $1 \le i \le N$，将格子 $(S_i^r + k_r, S_i^c + k_c)$ 涂成黑色。

高桥君的目标是在操作结束后，使得对于所有 $1 \le i \le M$，格子 $(T_i^r, T_i^c)$ 均被涂成黑色，且其余所有格子均为白色。
请判断高桥君能否达成目标；如果可以，请输出一种操作方案。
注意，不需要最小化操作次数。

---

### 约束条件
* $1 \le N \le 2 \times 10^5$
* $1 \le M \le 2 \times 10^5$
* $1 \le S_i^r, S_i^c \le 10^6$
* $1 \le T_i^r, T_i^c \le 10^6$
* 所有的 $(S_i^r, S_i^c)$ 互不相同。
* 所有的 $(T_i^r, T_i^c)$ 互不相同。
* 输入中的所有值均为整数。

---

### 输入
输入通过标准输入按以下格式给出：
```text
N M
S_1^r S_1^c
S_2^r S_2^c
:
S_N^r S_N^c
T_1^r T_1^c
T_2^r T_2^c
:
T_M^r T_M^c
```

### 输出
如果无法达成目标，请输出 `-1`。
如果可以，请在第一行输出操作次数 $X$（$0 \le X \le 2$），并在接下来的 $X$ 行中输出方案。
在第 $(i+1)$ 行（$1 \le i \le X$），以空格分隔输出第 $i$ 次操作选择的整数 $k_r, k_c$。

如果存在多种达成目标的操作方案，输出其中任意一种均可。

---

### 样例输入 1
```text
3 5
2 1
1 2
2 3
1 3
2 2
3 1
2 4
3 3
```

### 样例输出 1
```text
2
0 1
1 0
```
$S = \{(2, 1), (1, 2), (2, 3)\}$，$T = \{(1, 3), (2, 2), (3, 1), (2, 4), (3, 3)\}$。
（原题此处附有示意图：左下角图示了格子 $(2, 1), (1, 2), (2, 3)$，右下角图示了格子 $(1, 3), (2, 2), (3, 1), (2, 4), (3, 3)$。）

首先，选择 $(k_r, k_c) = (0, 1)$ 进行操作，会涂黑左下角图中的红色部分。
接着，选择 $(k_r, k_c) = (1, 0)$ 进行操作，会涂黑右下角图中的蓝色和紫色部分。紫色的格子表示在第 $1$ 次操作中就已经被涂黑的位置。
经过 $2$ 次操作后，仅有格子 $(1, 3), (2, 2), (3, 1), (2, 4), (3, 3)$ 被涂黑，因此这是满足条件的输出示例之一。

---

### 样例输入 2
```text
2 3
1 1
1 2
1 1
1 2
2 1
```

### 样例输出 2
```text
-1
```

---

### 样例输入 3
```text
5 9
1 1
1 2
1 3
1 4
2 1
1 1
1 2
1 3
1 4
1 5
1 6
2 1
2 2
2 3
```

### 样例输出 3
```text
-1
```
由于无法在 $2$ 次或更少的操作内按条件涂色，因此输出 `-1`。

# AC Code
``` python
import sys  
  
def main():  
  
    n, m = map(int, sys.stdin.readline().strip().split())  
  
    srr = []  
    trr = []  
  
    for _ in range(n):  
        x, y = map(int, sys.stdin.readline().strip().split())  
        srr.append((x, y))  
  
    for _ in range(m):  
        x, y = map(int, sys.stdin.readline().strip().split())  
        trr.append((x, y))  
  
  
    if m < n or m > 2 * n:  
        print(-1)  
        return  
  
    s_min = min(srr)  
    s_max = max(srr)  
    t_min = min(trr)  
    t_max = max(trr)  
  
    k1_x, k1_y = t_min[0] - s_min[0], t_min[1] - s_min[1]  
    k2_x, k2_y = t_max[0] - s_max[0], t_max[1] - s_max[1]  
  
    t_set = set(trr)  
    covered = set()  
  
    for x, y in srr:  
        p1 = (x + k1_x, y + k1_y)  
        p2 = (x + k2_x, y + k2_y)  
  
        # 只要有任何一个点落在目标 T 之外（多涂了），直接无解  
        if p1 not in t_set or p2 not in t_set:  
            print(-1)  
            return  
  
        covered.add(p1)  
        covered.add(p2)  
  
        # 所有的点都在 T 内，且总数刚好覆盖满 m 个，说明完全一致  
    if len(covered) == m:  
        if (k1_x, k1_y) == (k2_x, k2_y):  
            print(1)  
            print(k1_x, k1_y)  
        else:  
            print(2)  
            print(k1_x, k1_y)  
            print(k2_x, k2_y)  
    else:  
        # 有漏涂的格子（比如样例 3 漏了 (2, 2)）  
        print(-1)  
          
  
if __name__ == "__main__":  
    main()
```