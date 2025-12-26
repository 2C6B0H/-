# Assignment #D: Mock Exam

Updated 1955 GMT+8 Dec 5, 2025

2025 fall, Complied by <mark>同学的姓名、院系</mark>



>**说明：**
>
>1. Dec⽉考： AC6<mark>（请改为同学的通过数）</mark> 。考试题⽬都在“题库（包括计概、数算题目）”⾥⾯，按照数字题号能找到，可以重新提交。作业中提交⾃⼰最满意版本的代码和截图。
>
>2. 解题与记录：对于每一个题目，请提供其解题思路（可选），并附上使用Python或C++编写的源代码（确保已在OpenJudge， Codeforces，LeetCode等平台上获得Accepted）。请将这些信息连同显示“Accepted”的截图一起填写到下方的作业模板中。（推荐使用Typora https://typoraio.cn 进行编辑，当然你也可以选择Word。）无论题目是否已通过，请标明每个题目大致花费的时间。
>
>3. 提交安排：提交时，请首先上传PDF格式的文件，并将.md或.doc格式的文件作为附件上传至右侧的“作业评论”区。确保你的Canvas账户有一个清晰可见的本人头像，提交的文件为PDF格式，并且“作业评论”区包含上传的.md或.doc附件。
> 
>4. 延迟提交：如果你预计无法在截止日期前提交作业，请提前告知具体原因。这有助于我们了解情况并可能为你提供适当的延期或其他帮助。  
>
>请按照上述指导认真准备和提交作业，以保证顺利完成课程要求。





## 1. 题目

### E02734:十进制到八进制 

http://cs101.openjudge.cn/practice/02734

思路：

除八倒取余数法

代码

```python
def main():
    n=int(input())
    res=[]
    while n:
        res.append(n%8)
        n=n//8
    res.reverse()
    print(''.join(map(str,res)))

if __name__=="__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251206214844978](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251206214844978.png)

### M21509:序列的中位数

heap, http://cs101.openjudge.cn/practice/21509

思路：

用一个最大堆，一个最小堆，将序列分成两半，最大堆的顶部就是中位数

代码

```python
def main():
    n=int(input())
    data_str=input().split()
    data=list(map(int,data_str))
    import heapq
    max_heap=[]
    min_heap=[]

    for i in range(n):
        num=data[i]

        if not max_heap or num<=-max_heap[0]:
            heapq.heappush(max_heap,-num)
        else:
            heapq.heappush(min_heap,num)

        if len(max_heap) > len(min_heap)+1:
            moved=-heapq.heappop(max_heap)
            heapq.heappush(min_heap,moved)
        elif len(min_heap)>len(max_heap):
            moved = heapq.heappop(min_heap)
            heapq.heappush(max_heap, -moved)

        if i%2==0:
            mid=-max_heap[0]
            print(mid)


if __name__=="__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251206223539586](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251206223539586.png)



### M27306: 植物观察

disjoint set, bfs, http://cs101.openjudge.cn/practice/27306/

思路：

1. 使用并查集来管理相同种类的植物集合
2. 维护一个`enemy`数组记录每个集合的对立集合
3. 对于每个约束条件：如果要求两个植物相同种类：检查它们是否已经在对立集合中，如果是则出现矛盾否则合并它们的集合;如果要求两个植物不同种类：检查它们是否已经在同一集合中，如果是则出现矛盾否则建立对立关系，合并相应的集合

代码

```python
def main():
    import sys
    data = sys.stdin.read().split()
    if not data:
        return

    n, m = int(data[0]), int(data[1])
    parent = list(range(n))
    enemy = [-1] * n

    def find(x):
        if parent[x] != x:
            parent[x] = find(parent[x])
        return parent[x]

    for i in range(m):
        a, b, s = int(data[3 * i + 2]), int(data[3 * i + 3]), int(data[3 * i + 4])
        root_a = find(a)
        root_b = find(b)

        if s==0:
            if root_a == root_b:
                continue
            if enemy[root_a]!=-1 and find(enemy[root_a])==root_b:
                print("NO")
                return
            parent[root_b]=root_a
            if enemy[root_b]!=-1:
                if enemy[root_a]==-1:
                    enemy[root_a]=enemy[root_b]
                else:

                    enemy_root=find(enemy[root_a])
                    other_enemy=find(enemy[root_b])
                    if enemy_root!=other_enemy:
                        parent[other_enemy]=enemy_root

        else:
            if root_a==root_b:
                print("NO")
                return

            if enemy[root_a]==-1:
                enemy[root_a]=b
            if enemy[root_b]==-1:
                enemy[root_b]=a

            enemy_a=find(enemy[root_a])
            enemy_b=find(enemy[root_b])

            if enemy_a !=root_b:
                parent[root_b]=enemy_a
            if enemy_b !=root_a:
                parent[root_a]=enemy_b

    print("YES")
if __name__ == "__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251208190222006](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251208190222006.png)





### M29740:神经网络

Topological order, http://cs101.openjudge.cn/practice/29740/


思路：

用AI写的

代码

```python
import sys
from collections import deque


def main():
    data = sys.stdin.read().split()
    if not data:
        print("NULL")
        return

    n, p = int(data[0]), int(data[1])
    index = 2

    initial_state = [0] * (n + 1)
    threshold = [0] * (n + 1)
    graph = [[] for _ in range(n + 1)]
    indegree = [0] * (n + 1)
    outdegree = [0] * (n + 1)
    weights = {}


    for i in range(1, n + 1):
        initial_state[i] = int(data[index])
        threshold[i] = int(data[index + 1])
        index += 2


    for _ in range(p):
        i, j, w = int(data[index]), int(data[index + 1]), int(data[index + 2])
        index += 3


        if (i, j) in weights:
            weights[(i, j)] += w
        else:
            weights[(i, j)] = w
            graph[i].append(j)
            indegree[j] += 1
            outdegree[i] += 1


    temp_indegree = indegree[:]
    q = deque()
    for i in range(1, n + 1):
        if temp_indegree[i] == 0:
            q.append(i)

    order = []
    while q:
        u = q.popleft()
        order.append(u)
        for v in graph[u]:
            temp_indegree[v] -= 1
            if temp_indegree[v] == 0:
                q.append(v)


    if len(order) < n:
        print("NULL")
        return


    activation = [0] * (n + 1)


    for i in range(1, n + 1):
        if indegree[i] == 0:
            activation[i] = initial_state[i]


    for node in order:

        if indegree[node] == 0:
            continue


        total = 0
        for i in range(1, n + 1):
            if (i, node) in weights and activation[i] > 0:
                total += weights[(i, node)] * activation[i]


        activation[node] = total - threshold[node]
        if activation[node] <= 0:
            activation[node] = 0


    output_nodes = []
    for i in range(1, n + 1):
        if outdegree[i] == 0 and activation[i] > 0:
            output_nodes.append((i, activation[i]))


    if not output_nodes:
        print("NULL")
    else:
        output_nodes.sort(key=lambda x: x[0])
        for node, val in output_nodes:
            print(f"{node} {val}")


if __name__ == "__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251208201205320](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251208201205320.png)



### T27351:01最小生成树 

mst, http://cs101.openjudge.cn/practice/27351/

思路：



代码

```python

```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>





### T30193:哈密顿激活层

DFS+剪枝, http://cs101.openjudge.cn/practice/30193/

思路：



代码

```python

```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>





## 2. 学习总结和收获

如果作业题目简单，有否额外练习题目，比如：OJ“计概2025fall每日选做”、CF、LeetCode、洛谷等网站题目。

1.题目都好难，基本上都需要AI的辅助

2.上周因为生病没能参加机考，后续自己写题目比较仓促，但是对堆的用法有了更多的了解
