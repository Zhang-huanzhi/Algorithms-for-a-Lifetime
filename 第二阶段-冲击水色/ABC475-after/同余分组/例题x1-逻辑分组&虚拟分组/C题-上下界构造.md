https://atcoder.jp/contests/abc486/tasks/abc486_c

---

### C - Skip Lighting
**时间限制：** 2 sec / **内存限制：** 1024 MiB  
**分值：** 300 分

#### 问题描述
有 $N$ 盏灯排成一横排，初始时全部处于熄灭状态。

给定一个整数 $K$。你可以进行任意次以下操作：
* 选择 $1$ 盏灯，接着重复任意次“选择前一次选中的灯右侧第 $K$ 盏灯”。最后将选中的所有灯一并点亮。

可以再次点亮已经处于点亮状态的灯。

给定一个长度为 $N$ 的字符串 $S$。请计算使所有灯达到如下目标状态所需的最小操作次数：对于从左数第 $i$ 盏灯，如果 $S_i$ 为 `o` 则处于点亮状态，如果为 `.` 则处于熄灭状态。

#### 约束条件
* $1 \le K < N \le 3 \times 10^5$
* $N, K$ 为整数
* $S$ 是由 `o` 和 `.` 组成的长度为 $N$ 的字符串

#### 输入
输入以如下格式从标准输入给出：
```text
N K
S
```
*(注：原题面中输入格式为两行，第一行 $N$ 和 $K$，第二行 $S$)*
```text
N K
S
```
（对应原格式：
$N$ $K$
$S$）

#### 输出
输出答案。

---

#### 样例输入 1
```text
11 2
o.o...o.o.o
```

#### 样例输出 1
```text
2
```
通过以下 $2$ 次操作可以达到目标状态：
* 点亮从左数第 $1, 3$ 盏灯
* 点亮从左数第 $7, 9, 11$ 盏灯

另一方面，无法通过 $1$ 次及以下操作达到目标状态。例如，如果只进行点亮从左数第 $1, 3, 5, 7, 9, 11$ 盏灯的操作，从左数第 $5$ 盏灯就无法处于熄灭状态。

因此，请输出 `2`。

---

#### 样例输入 2
```text
8 3
ooo.oooo
```

#### 样例输出 2
```text
4
```
通过以下 $4$ 次操作可以达到目标状态：
* 点亮从左数第 $1$ 盏灯
* 点亮从左数第 $3, 6$ 盏灯
* 点亮从左数第 $2, 5, 8$ 盏灯
* 点亮从左数第 $7$ 盏灯

---

#### 样例输入 3
```text
40 5
.oooo.o..o...oo.oo..o.oo.oo..o..o..o.oo.
```

#### 样例输出 3
```text
14
```

# AC 逻辑分组
``` python
import sys  
  
def main():  
  
    n, k = map(int, sys.stdin.readline().strip().split())  
  
    s = list(sys.stdin.readline().strip())  
  
    ans = 0  
  
    for i in range(n):  
        if s[i] == 'o' and (i < k or s[i - k] == '.'):  
            ans += 1  
  
    print(ans)  
      
if __name__ == "__main__":  
    main()
```

# AC 物理分组
``` python
import sys

def main():

    n, k = map(int, sys.stdin.readline().strip().split())

    s = list(sys.stdin.readline().strip())

    arr = [ [] for _ in range(k)]

    for i in range(n):

        arr[i % k].append(s[i])

    # print(arr)

    cnt = 0
    # 还要把连续的记录整合一个，应该也是n
    for xrr in arr:
        state = False
        for i in range(len(xrr)):
            if xrr[i] == 'o' and state == False:
                cnt += 1
                state = True
            elif xrr[i] == '.' and state == True:
                state = False

    print(cnt)

if __name__ == "__main__":
    main()
```