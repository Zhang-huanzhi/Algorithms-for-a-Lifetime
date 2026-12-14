https://atcoder.jp/contests/abc488/tasks/abc488_d

---

**D - Moving Rooms**  
时间限制: 2 sec / 内存限制: 1024 MiB

分值：400 分

### 问题描述
有 $N$ 个房间，编号为房间 $1, 2, \dots, N$。此外，还有 $N$ 个人，编号为人 $1, 2, \dots, N$。

最初，对于每个 $i = 1, 2, \dots, N$，人 $i$ 位于房间 $i$ 中。

考虑以下操作：

- **操作**：对于 $i = 1, 2, \dots, N$ 同时执行：当前位于房间 $i$ 中的所有人全部移动到房间 $P_i$。

请计算满足以下条件的整数对 $(x, y)$（$1 \le x < y \le N$）的个数。

- **条件**：通过进行 $1$ 次及以上任意次数的操作，能够使人 $x$ 和人 $y$ 位于同一个房间。

### 约束条件
- $2 \le N \le 2 \times 10^5$
- $1 \le P_i \le N$
- 输入全为整数

### 输入
输入按以下格式从标准输入给出：

```text
N
P_1 P_2 ... P_N
```

### 输出
输出答案。

### 样例输入 1
```text
6
4 5 4 1 2 3
```

### 样例输出 1
```text
2
```
满足条件的数对有 $(1, 3), (4, 6)$ 共 $2$ 个。

例如，进行 $1$ 次操作后，人 $1$ 移动路径为房间 $1 \to 4$，人 $3$ 移动路径为房间 $3 \to 4$。此外，进行 $2$ 次操作后，人 $4$ 移动路径为房间 $4 \to 1 \to 4$，人 $6$ 移动路径为房间 $6 \to 3 \to 4$。

### 样例输入 2
```text
10
3 1 4 1 5 9 2 6 5 3
```

### 样例输出 2
```text
9
```

### 样例输入 3
```text
15
13 10 9 12 15 10 3 15 12 6 14 2 3 13 3
```

### 样例输出 3
```text
49
```

# AC Code
``` python
import sys

def main():

    n = int(sys.stdin.readline().strip())
    prr = [0] + list(map(int, sys.stdin.readline().strip().split()))

    # 双枚举For，肯定不行，那就是找不变量，最好建一个桶？# 并查集？

    # arr[i] 表示 房间i可以有谁， 额额额，我怎么感觉有后效性呢，存在可以有，但是不能共存的两人？那就太复杂了吧, 不对，最差情况也是成环，多循环几次就行

    for _ in range(20):
        prr = [prr[x] for x in prr]

    arr = [0] * (n + 1)
    for i in range(1, n + 1):
        arr[prr[i]] += 1

    ans = 0
    for x in arr:
        ans += x * (x - 1) // 2

    print(ans)
if __name__ == "__main__":
    main()
```