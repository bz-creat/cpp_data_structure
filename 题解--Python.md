# 题解

## 1.[P1990 覆盖墙壁 - 洛谷](https://www.luogu.com.cn/problem/P1990#ide)

设$F_n$为填满2xn墙壁的方案总数，边界条件$F_0=1$，对于k<0,$F_K=0$

现在考虑最后放的情况：

1. 放一个2x1的砖块（竖放）：方案数显然为$F_{n-1}$;

2. 放两个2x1的砖块（横放）：方案数显然为$F_{n-2}$;

3. 放一个L型砖块（可以翻转着放，所以这样放的总方案数要 **乘 2**）：但这样会带来一个突出，怎么消除呢？

   - 再放一个L型砖块，恰好消去突出，方案数为$F_{n-3}$;
   - 横放一个2x1的砖块，再放一个L型砖块，方案数为$F_{n-4}$;
   - 2x1的砖块可以交替的放下去，直到恰好填满整个墙壁

   综上，最后放一个L型砖得到的方案数是$2 \times (F_{n-3}+F_{n-4}+F_{n-5}+...+F_0)$

综上三种情况，得：
$$
F_n=(\sum_{i=0}^{n-1} F_i)+(\sum_{i=0}^{n-3} F_i)
$$
化简：
$$
令n=k,F_k=F_{k-1}+F_{k-2}+2\times F_{k-3}+2\times(\sum_{i=0}^{k-4}F_i)
$$

$$
令n=k-1,F_{k-1}=F_{k-2}+F_{k-3}+2\times(\sum_{i=0}^{k-4}F_i)
$$

$$
做差得: F_k=2\times F_{k-1}+F_{k-3}
$$

，接下来，就火热的写代码吧

```python
n = int(input())
MOD = 10000

if n==1:
    print(1)
elif n==2:
    print(2)
elif n==3:
    print(5)
else:
    dp1,dp2,dp3=1,2,5
    for _ in range(4,n+1):
        dp_i=(2*dp3+dp1)%MOD
        dp1,dp2,dp3=dp2,dp3,dp_i
	print(dp3%MOD)
```

---

## 2、[P3612 [USACO17JAN\] Secret Cow Code S - 洛谷](https://www.luogu.com.cn/problem/P3612#ide)

初始字符串记为$S_0$,长度$L_0=len(S_0)$

由题意得：$F(T)=T+rorate(T)$,其中rotate(T)是T的最后一个字符移至首位

无限字符串：由迭代不断生成，$S_0->S_1->S_2->...$，其中$S_k=F(S_{k-1})$,长度$L_k=2^k \cdot L_0$

寻找位置映射的规律：

设$S_k=A+B$，其中$A=S_{k-1}$(前半段)，$B=totate(S_{k-1})$(后半段)

1. 若$N\leq H$：第N个字符在A中，即与$S_{k-1}$的第N个字符相同

2. 若$N>H$：设$M=N-H$(后半段相对位置)，则第N个字符与$S_{k-1}$的第$f(M)$个字符相同，其中：
   $$
   f(M)=
   \begin{cases}
   L_{k-1}&M=1\\
   M-1&M>1
   \end{cases}
   $$
   不断的迭代回退，得到结果，不去真的生成字符串，而是在原字符串中定位

   ```python
   s,N=input().split()
   N=int(N)
   init_len=len(s)
   total_len=init_len
   
   while total_len<N:
       total_len*=2
   
   while total_len>init_len:
       half=total_len//2
       if N>half: #在后半段，那就找到在上一次的原字符串中的位置
           N-=half #在右半段中的相对位置
           if N==1:
               N=half
           else:
               N-=1
       total_len=half
   
   print(s[N-1])
   ```

   ---
## 3、吃奶酪  [P1433 吃奶酪 - 洛谷](https://www.luogu.com.cn/problem/P1433#ide)

本题主要采取**状压DP**来求解，状压DP的时间复杂度为$O(n^22^n)$，通常只能通过$N\leq 21$的数据范围，本题的数据范围为$N \leq 15$，因此可以使用状压DP

   **思路：**

   定义一个数组$F_{i,j}$，表示老鼠走到第$i$个奶酪，且走过的二进制状态为$j$时，最短的距离

   首先要将$F$数组进行初始化为极大值，再依次初始化（只经过第$i$块奶酪的距离即为第$i$块奶酪与坐标原点的距离）

   接下来是三层循环，分别枚举**所有可能的二进制状态**、**当前所在位置 和 能在此状态下到达其他未走过点的位置**

   在第二层循环中，我们需要判断一下$i$在当前的二进制状态下是否已经走过了；第三层循环亦是如此

   接下来就是**状态转移**了：

   设此时的二进制状态为$k$，终点为$i$，起点为$j$，可得状态转移方程为：
$$
   F_{i,k}=min(F_{i,k} \;,\;F_{j,k-2^{i-1}}+A_{i,j})
$$

​	$F_{j,k-2^{i-1}}$为在$j$点且没有走过$i$点的最短距离，$A_{i,j}$表示从$i$到$j$的距离

​	最后，找出$F_{i,2^N-1}$中的最小值就是最终的答案了

```python
import math

#采用状压和DP进行求解
n=int(input())
cheese=[tuple(map(float,input().split())) for _ in range(n)]

#首先计算起点到各奶酪的距离
start_dist=[math.hypot(x,y) for x,y in cheese]
#计算各奶酪之间的距离
dist=[[0.0]*n for _ in range(n)]
for i in range(n):
    x1,y1=cheese[i]
    for j in range(n):
        x2,y2=cheese[j]
        dist[i][j]=math.hypot(x2-x1,y2-y1)

#DP初始化：dp[mask][u] = 已吃mask对应的奶酪，当前在u处的最短距离
INF=float('inf')
dp=[[INF]*n for _ in range(1<<n)]
for u in range(n):
    dp[1<<u][u]=start_dist[u]

#状态转移:枚举所有的mask，更新dp
for mask in range(1,1<<n):
    #枚举当前所在的奶酪
    for u in range(n):
        if not (mask & (1<<u)): #mask中没有u
            continue
        #枚举要去吃的奶酪
        for v in range(n):
            if mask & (1<<v): #已经被吃了
                continue
            new_mask=mask | (1<<v)
            new_dist=dp[mask][u]+dist[u][v]
            if new_dist<dp[new_mask][v]:
                dp[new_mask][v]=new_dist

ans=min(dp[(1<<n)-1][u] for u in range(n))
print("{0:.2f}".format(ans))

```

---

## 4、[P1164 小A点菜 - 洛谷](https://www.luogu.com.cn/problem/P1164#ide)

此题的核心在于对于某一道菜选还是不选

首先，我们设：

$N：$菜品种类数

$M：$总金额

$a_i：$第$\;i\;$道菜的价格

对于 $dp[i][j]=前i道菜中选择若干道，恰好花费j元的方案总数$

初始化DP基准条件
$$
dp[0][j]=\begin{cases}
1&(j=0) \text{无菜可选，什么都不选}\\
0&(j>0) \text{无菜可选，无法花掉非0元}
\end{cases} \\
dp[i][0]=1 (i\in [1,N])
$$
状态转移方程：
$$
dp[i][j]=\underbrace{dp[i-1][j]}_{\text{不选第}i\text{道菜}}\;+\;
\begin{cases}
dp[i-1][j-a_i]&(j\geq a_i)\\
0&(j<a_i)
\end{cases}
$$
**后一项代表选第$i$道菜**

注意到：我们计算时使用的只是$dp[i-1]...$，和再前面的就无关了，所以可以压缩为一维数组

$dp[j]=\text{当前考虑完前k道菜后，恰好花费j元的方案总数}$

但需注意的是，遍历第$k$道菜时，需逆序遍历$j(从M到a_k)$，转移方程为：
$$
dp[j] \;<-\; dp[j]\;+\;dp[j-a_k]
$$
如果不逆序遍历的话，$dp[j-a_k]$将会被先更新，这会导致一道菜被多次选择

```python
n,m=map(int,input().split())
a=list(map(int,input().split()))

dp=[0]*(m+1) #dp[j]表示花j元的方案数
dp[0]=1

for price in a:
    for j in range(m,price-1,-1):
        dp[j]+=dp[j-price]
print(dp[m])
```

---

## 5、黑塔空间站 [Problem - B - Codeforces](https://codeforces.com/group/k0zUef4nAx/contest/643275/problem/B)

题目要求摆放$n\times n$个奇物（n为奇数），使得每一行、每一列的异或和的最大值$m$最小，并构造出具体方案。我们采用**异或的性质和循环移位矩阵的构造**来解题：

首先，我们要推导出**异或和公式**：$1到n$的异或和公式（记为$S$）有固定规律：（需注意是对于n为奇数而言,打表推断即可）
$$
S=
\begin{cases}
1&(n\;mod\;4=1)\\
0&(n\;mod\;4=3)
\end{cases}
$$
**对于最优的$m$的确定：**

- $n\;mod\;4=3$：1到n的异或和为0，可构造每行/每列的异或和为0，故$m=0$
- $n\;mod\;4=1$：1到n的异或和为1，可构造每行/每列的异或和为1，故$m=1$

**对于矩阵的构造：**采用循环移位矩阵
$$
第i行第j列的元素为(i+j-2)\;mod\;n+1(i,j从1开始)
$$

```python
n=int(input())

if n==1:
    m=1
else:
    if n%4==1:
        m=1
    else n%4==3:
        m=0
matrix=[]
for i in range(1,n+1):
    row=[]
    for j in range(1,n+1):
        val=(i+j-2)%n+1
        row.append(str(val))
    matrix.append(' '.join(row))
    
print(m)
print('\n'.join(matrix))
```

---

## 6、简单题  [Problem - C - Codeforces](https://codeforces.com/group/k0zUef4nAx/contest/643275/problem/C)

对于此题，将“可爱值”转化为数值和：

- 字符1 -> 数值+1
- 字符0 -> 数值-1

则，此时一个字串的可爱值=该字串所有字符对应的数值的和

将串切割成前k个字符$(1\leq k\leq n-1)$和后$n-k$个字符，设$f(x)$为乘积
$$
f(x)=x\times (C-x) \\ \text（{C=total\_sum是一个固定值}）
$$
代码如下：

```python
import sys

def main():
    input=sys.stdin.read
    data=input().split()
    idx=0
    T=int(data[idx])
    idx+=1
    for _ in range(T):
        n=int(data[idx])
        idx+=1
        s=data[idx]
        idx+=1
        
    total_sum=0
    for c in s:
        total_sum+=1 if c=='1' else -1
    max_prod=-float('inf')
    current_sum=0
    for i in range(n-1):
        current_sum+=1 if s[i]=='1' else -1
        prod=current_sum*(total_sum-current_sum)
        if prod>max_prod:
            max_prod=prod
   	print(max_prod)
```

---

## 7、提瓦特大陆  [Problem - D - Codeforces](https://codeforces.com/group/k0zUef4nAx/contest/643275/problem/D)

本题采用“步数”DP：

本质是一个$n$个结点、$m$条无向边的连通图，$C_{u,v}$表示边$u->v$的通行时间

额外耗时$w_j$只于步数相关，因此可以预处理：

- 所有“从1出发，恰好走k步到u的最小边权和”
- 询问时，计算“预处理的最小边权和+前k个w的和”，取最小值

核心：

$dp[j][u]$：表示从1出发，恰好走k步，，到达u号结点时，路径边权的最小值

状态转移方程：
$$
dp[k][u]=min(dp[k-1][v]+c[v,u])\;\;\;\text{v是u的所有邻接节点}
$$
 可首先计算前缀和，$s[k]=w_1+w_2+...+w_k\;(k \in[1,n-1])$，对应走k步的额外耗时

遍历k=1~n-1,计算$dp[k][t]+s[k]$，取最小值即为答案

```python
import sys
def main():
    input = sys.stdin.read().split()
    ptr = 0
    n, m = int(input[ptr]), int(input[ptr+1])
    ptr += 2
    
    # 构建邻接表：adj[u]存储(邻接节点v, 边权c)
    adj = [[] for _ in range(n+1)]
    INF = 1 << 60  # 定义无穷大（超过最大可能边权和：500*1e9=5e11）
    for _ in range(m):
        u = int(input[ptr])
        v = int(input[ptr+1])
        c = int(input[ptr+2])
        ptr += 3
        adj[u].append((v, c))
        adj[v].append((u, c))
    
    # 预处理dist[k][u]：k步到u的最小边权和
    max_k = n - 1
    dist = [[INF]*(n+1) for _ in range(max_k + 1)]
    dist[0][1] = 0  # 初始状态：0步到1号节点
    
    for k in range(1, max_k + 1):
        for u in range(1, n+1):
            # 遍历u的所有邻接节点v，更新dist[k][u]
            for (v, c) in adj[u]:
                if dist[k-1][v] + c < dist[k][u]:
                    dist[k][u] = dist[k-1][v] + c
    
    # 处理询问
    q = int(input[ptr])
    ptr += 1
    for _ in range(q):
        t = int(input[ptr])
        ws = list(map(int, input[ptr+1:ptr+n]))  # w1~w(n-1)
        ptr += n
        
        # 计算前缀和
        prefix = [0]*(max_k + 1)
        for k in range(1, max_k + 1):
            prefix[k] = prefix[k-1] + ws[k-1]
        
        # 找最小总耗时
        res = INF
        for k in range(1, max_k + 1):
            if dist[k][t] == INF:
                continue
            current = dist[k][t] + prefix[k]
            if current < res:
                res = current
        print(res)

if __name__ == '__main__':
    main()
```

---

## 8、石头剪刀布  [Problem - H - Codeforces](https://codeforces.com/group/k0zUef4nAx/contest/643275/problem/H)

首先，第一轮赢的概率是$1/n$，注意：**必须第一轮赢，最后才能赢**。原因在于，假如Alice出石头，Bob出剪刀，Alice拿下一局胜利，下一局，Alice明确知道Bob不能出剪刀了，只要出布就不会输，以此类推，所以Bob永远拿不下比全局更好的结果

```python
n,m=map(int,input().split())
print(f"1/{n}")
```

---

## 9、班长大人  [Problem - F - Codeforces](https://codeforces.com/group/k0zUef4nAx/contest/643275/problem/F)

采用差分数组进行求解，差分数组是一种通过**区间标记+前缀和**的数据结构，核心思想是将“区间增减”转化为“两点标记”，在通过前缀和还原区间内的数值

定义差分数组$diff$，长度为$m+2$，（避免r+1)越界，初始值为：
$$
diff[t]=0\;\; \forall t\in \{1,2,...,m+1\}
$$
对于任意空闲区间$[l,r]$，为了使$cnt(t)$在$t=l$到$t=r$时均增加1，只需对$diff$做如下标记：
$$
diff[l] \leftarrow diff[l]+1 \\
diff[r+1] \leftarrow diff[r+1]-1
$$
对$diff$求前缀和，得到$cnt(t)$：
$$
cnt(t)=\sum_{k=1}^{t} diff[k]
$$
代码如下：
```c++
#include<iostream>
#include<vector>

using namespace std;

int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int n,m;
    cin>>n>>m;
    
    vector<int> diff(m+2,0);
    
    for(int i=0;i<n;i++){
        int p;
        cin>>p;
        for(int j=0;j<p;j++){
            int l,r;
            cin>>l>>r;
            diff[i]++;
            if(r+1<=m)
                diff[r+1]--;
        }
    }
    
    int max_cnt=-1;
    int best_t=1;
    int current_cnt=0;
    
    for(int t=1;t<=m;t++){
        current_cnt+=diff[t];
        if(current_cnt>max_cnt){
            max_cnt=current_cnt;
            best_t=t;
        }
    }
    cout<<best_t<<" "<<(n-max_cnt)<<endl;
    return 0;
}
```

---

## 10、[你不能总活在那一刻 - 题目 - DUT Online Judge](http://dut-cpc.cn/contest/4/problem/9)

本题的核心在于找到最小的正整数$c$，使得线性组合$\sum_{i=1}^{n}Fib(k^{a_i}-1)\cdot x_i=c$有整数解。需用到**贝祖定理、斐波那契额数的性质和模运算的周期性**：

**贝祖定理**：对于整数$a_1,a_2,...,a_n$，存在整数$x_1,x_2,...,x_n$使得$\sum a_i x_i=c$的**充要**条件是$c$是$a_1,a_2,...,a_n$的**最大公倍数(GCD)的倍数**

据此，最小的正整数$c$就是所有$Fib(k^{a_i}-1)$的**最大公约数**

**斐波那契数列有一个重要的数论性质**：对于任意的正整数$m,n$，有：

$gcd(Fib(m),Fib(n))=Fib(gcd(m,n))$

推广到多个数：对于n个正整数$m_1,m_2,...,m_n$，有：

$gcd(Fib(m_1),Fib(m_2),...,Fib(m_n))=Fib(gcd(m_1,m_2,...,m_n))$

这意味着，要求所有的$Fib(k^{a_i}-1)$的GCD，最需求他们的下标$k^{a_i}-1$的GCD，再求该GCD对应的斐波那契数

对于形如$k^a-1$的数，有一**重要性质：**
$$
若k>1且a,b为正整数，则gcd(k^a-1,k^b-1)=k^{gcd(a,b)}-1
$$
此时，我们需要计算$Fib(k^g-1)$，但k和g可能很大，这就需要用到斐波那契数列的**模周期性**（Pisano周期）：

对于任意的正整数$m$，斐波那契数列的模m的结果是**周期变化**的，这个周期称为**Pisano周期**，记为$\pi(m)$。即：
$$
Fib(n)\;\;mod\;m=Fib(n\;\;mod\;\;\pi(m))\;\;mod\;\; m 
$$
最后就是计算$Fib(k^g-1)\;mod\;998244353$

对于$k^g\;\;mod\;\; \pi$可以通过**快速幂**高效计算，时间复杂度为$O(lo\mathrm{g}\;g )$



```
```

---

## 11、

主要使用裴蜀定理和扩展欧几里得算法：

我们先来了解一下**裴蜀定理**：
$$
如果a和b是不全为0的整数，则有整数x、y，使得ax+by=gcd(a,b)，且gcd(a,b)是所有形如ax+by的整数中最小的正数\\
对于裴蜀定理的证明：\\
考虑\;gcd(a,b)=gcd(b,a\%b=>r_1)=gcd(r_1,b\%r_1=>r_2)=gcd(r_2,r_1\%r_2=>r_3)=gcd(r_3,r_2\%r_3==0)\\
而r_3=g,则r_3=r_1-?r_2=r_1-?(b-?r_1)=?b+?(a-?b)=?a+?b，故定理的前半句话得证\\
对于后半句话，考虑辗转的过程，就是在不断的通过x、y来缩小a、b间的距离。故然gcd(a,b)是满足ax+by的最小正数
$$
其中，我们不难发现：**a和b的最大公约数 = ax和by，随意给定整数x、y，能得到的最小正数的差值**

同时，裴蜀定理也有一些重要的推论：

- 如果$a和b$是不全为0的整数，$a和b$互质，当且仅当存在整数x,y，使$ax+by=1$

- 如果$a和b$是不全为0的整数，并且$ax+by=c$，那么$c$一定是$gcd(a,b)$的整数倍
  $$
  对于第二条推论的证明，我们考虑\\
  a=12\quad b=8\quad 很显然的得到gcd=4\quad \\
  即有ax+by=4\;如果不是整数倍关系，假定存在ax+by=10\\
  那么做差之后得到ax+by=2,这说明ax与by的最大差值是2，而不是4，矛盾!
  $$
  

- $a和b$两项的裴蜀定理，可以推广到多项的情况

现在我们来考虑扩展欧几里得算法：
$$
对于方程ax+by=gcd(a,b),当a和b确定时，那么gcd(a,b)也确定，要保证入参a和b没有负数\\
扩展欧几里得算法可以给出a和b的最大公约数d、以及其中一个特解x、y\\
对于扩展欧几里得算法的理解:\\
考虑gcd(220,170)\;a_0\;b_0=gcd(170,50)\;a_1\;b_1=gcd(50,20)\;a_2\;b_2=gcd(20,10)\;a_3\;b_3=gcd(10,0)\;a_4\;b_4\\
对于10=1\times 10+0\times 0\quad 1就是x_4,0就是y_4\quad 可以发现后一个0是20\%10,也就是20-2\times10 \\
故10=1\times 10+0\times (20-2\times 10)=0\times 20+1\times 10 ,不难看出0就是x_3,1就是x_4\\
依次类推，最终解出\\
有了例子，我们抽象化一下：\\
gcd(a,b)\leftarrow gcd(a^,,b^,) \quad d=x^,a^,+y^,b^,\\
可以发现，a^,=b\;a\%b=b^,=a-\lfloor\frac{a}{b} \rfloor \times b\\
不难得到d=x^,b+y^,(a-\lfloor\frac{a}{b} \rfloor \times b)=y^,a+(x^,-y^, \times \lfloor\frac{a}{b} \rfloor)b
$$
不难发现，扩展欧几里得算法可以用来求逆元：

费马小定理求逆元时，要求模的数字必须为质数

扩展欧几里得算法求逆元时，不要求模的数字必须为质数，但**要求a和b互质**
$$
逆元就是x满足ax\%b=1,也就是ax=?b+1,即ax+by=1,所以扩展欧几里得算法可以应用\\
值得注意的是，求解出来的x可能为负解，这时可以使用x=(x\%mod+mod)\%mod
$$
 

---

## 12、A、城市在细雨中倾倒

1. 问题本质：通过最多k次“A-B”交换，能得到多少种不同的字符串

2. 数学模型：使用“状态距离”衡量可达性

   1. 状态的表示：每个字符串可以使用“A的位置”唯一表示，初始状态A的数量为c（固定不变），B的数量为d=n-c
   2. 状态间的距离：从初始状态到目标状态，需要移走s个A，同时移入s个A
   3. 若目标状态需要s次交换，则必须满足s<=k
   4. 同时，s不能超过A的总数，也不能超过B的总数，因此s的有效范围为：$0<=s<=min(k,c,d)$
   5. 每个s对应的状态数量：
      1. 对于每个有效的s：
         1. 从初始的c个A中选s个移走，有$c(c，s)$种选法（组合数）
         2. 从d个B的位置种选s个移入A：有$c(d,s)$种选法
         3. 因此，每个s对应$c(c,s) * c(d,s)$

3. 代码逻辑：

   要计算的结果是：$sum(C(c,s) * C(d,s)) $对s从0到$min(k,c,d)$累加，再取模$le9+7$

   1. 预处理阶乘和逆阶乘：

      预计算$fact[i]=i! mod MOD （阶乘）$

      预计算$inv_fact[i] = (i!)^(-1) mod MOD (阶乘的逆元，用费马小定理计算)$

      则$C(n,k) = fact[n] * inv_fact[k] * inv_fact[n-k] mod MOD$

      > [!CAUTION]
      >
      > 费马小定理：快速求逆元的条件
      >
      > 费马小定理指出：
      >
      > 如果MOD是质数，且b不是MOD的倍数（即$b mod MOD !=0$），那么：
      > $b^(MOD−2) mod  MOD = b^(−1) mod MOD$
      >
      > 简单说：当MOD是质数时，b的逆元等于 b 的 MOD-2 次方对 MOD 取余

$$
组合数公式是：
(\mathrm{C}(n, k) = \frac{n!}{k! \cdot (n-k)!})，但在模运算中：(\mathrm{C}(n, k) \mod MOD = \left( \frac{n!}{k! \cdot (n-k)!} \right) \mod MOD)
$$

$$
这里的除法无法直接计算，必须转化为乘法：(\frac{n!}{k! \cdot (n-k)!} \mod MOD = \left( n! \times (k!)^{-1} \times ((n-k)!)^{-1} \right) \mod MOD)
$$

$$
其中 ((k!)^{-1}) 和 (((n-k)!)^{-1}) 就是 (k!) 和 ((n-k)!) 在模 MOD 下的逆元。
$$

$$
利用公式 (\mathrm{C}(n, k) = fact[n] \times inv_fact[k] \times inv_fact[n-k] \mod MOD)，本质是用逆元代替了除法。
$$

---

## 13、
