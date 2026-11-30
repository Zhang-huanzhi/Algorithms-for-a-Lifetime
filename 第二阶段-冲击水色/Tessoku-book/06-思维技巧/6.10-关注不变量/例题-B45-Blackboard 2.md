**B45 - Blackboard 2**
时间限制: 1 sec / 内存限制: 1024 MiB

分值: 1000 分

### 题目描述
黑板上写有 3 个整数 $a, b, c$。你可以进行若干次如下操作：“从这 3 个整数中选择 2 个，将其中一个 $+1$，另一个 $-1$”。请问能否将黑板上写着的所有整数都变成 $0$？

### 约束条件
$-10^{18} \le a, b, c \le 10^{18}$

### 输入
输入按照以下格式从标准输入给出：
```text
a b c
```

### 输出
如果可以将黑板上写着的整数全部变成 $0$，请输出 `Yes`；否则请输出 `No`。

### 样例输入 1
```text
3 -4 1
```

### 样例输出 1
```text
Yes
```

因为可以通过以下方式改变 $(a, b, c)$，所以输出 `Yes`。

$(3,-4,1) \to (2,-3,1) \to (1,-2,1) \to (0,-1,1) \to (0,0,0)$

# AC Code
``` python
import sys  
  
def main():  
  
    a, b, c = map(int, sys.stdin.readline().strip().split())  
  
    if a + b + c != 0:  
        print("No")  
    else:  
        print("Yes")  
  
if __name__ == "__main__":  
    main()
```