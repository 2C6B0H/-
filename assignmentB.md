# Assignment #B: 图 (1/4)

Updated 2031 GMT+8 Nov 17, 2025

2025 fall, Complied by <mark>同学的姓名、院系</mark>





>**说明：**
>
>1. **解题与记录：**
>
>     对于每一个题目，请提供其解题思路（可选），并附上使用Python或C++编写的源代码（确保已在OpenJudge， Codeforces，LeetCode等平台上获得Accepted）。请将这些信息连同显示“Accepted”的截图一起填写到下方的作业模板中。（推荐使用Typora https://typoraio.cn 进行编辑，当然你也可以选择Word。）无论题目是否已通过，请标明每个题目大致花费的时间。
>
>2. **提交安排：**提交时，请首先上传PDF格式的文件，并将.md或.doc格式的文件作为附件上传至右侧的“作业评论”区。确保你的Canvas账户有一个清晰可见的本人头像，提交的文件为PDF格式，并且“作业评论”区包含上传的.md或.doc附件。
> 
>3. **延迟提交：**如果你预计无法在截止日期前提交作业，请提前告知具体原因。这有助于我们了解情况并可能为你提供适当的延期或其他帮助。  
>
>请按照上述指导认真准备和提交作业，以保证顺利完成课程要求。



## 1. 题目

### E07218: 献给阿尔吉侬的花束

bfs, http://cs101.openjudge.cn/practice/07218/

思路：

一开始用的深度优先搜索，发现有点问题，而且速度很慢，后来意识到应该用宽度优先搜索，用双端队列实现

代码：

```python
from collections import deque
def bfs(p, q, start_i, start_j, _map):
    moves = [
        (1,0), (-1,0),
        (0,1), (0,-1)
    ]
    visited=[[False]*p for _ in range(q)]
    queue=deque()
    queue.append((start_i,start_j,0))
    visited[start_j][start_i]=True

    while queue:
        i,j,steps=queue.popleft()

        for dx,dy in moves:
            ni,nj=i+dx,j+dy
            if 0<=ni<p and 0<=nj<q:
                if _map[nj][ni]=='E':
                    return steps+1
                elif _map[nj][ni]=='.' and  not visited[nj][ni]:
                    visited[nj][ni]=True
                    queue.append((ni,nj,steps+1))


    return 0

def main():
    n=int(input())
    for _ in range(n):
        _map=[]
        q,p=input().split()
        for row in range(int(q)):
             _map.append(input())
        i=0
        j=0
        for t in range(int(q)):
            for m in range(int(p)):
                if _map[t][m]=='S':
                    i=m
                    j=t
        res=bfs(int(p),int(q),i,j,_map)
        if res:
            print(res)
        else:
            print("oop!")


if __name__ == "__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251118142620008](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251118142620008.png)

用时：2h



### M27925: 小组队列

dict, queue, http://cs101.openjudge.cn/practice/27925/


思路：

先初始化一个小组的字典，以每个人为键，小组编号为值

再初始化一个队列的字典

在入队时先判断是否散客，如果是直接加一个新键，键和值都是这个散客的编号

如果不是散客，判断队列里面是否已有小组，如果没有，以小组的编号为键，把这个人放进去，如果有就加到已有的键里面去

出队时弹出最先编辑的键的第一个元素，同时每次出队都判断第一个键是否为空，如果是空则删除第一个键



代码：

```python
from collections import deque
def enqueue(person,group,group_queue):
    if person in group.keys():
        if group[person] in group_queue.keys():
            group_queue[group[person]].append(person)
        else:
            group_queue[group[person]]=deque()
            group_queue[group[person]].append(person)
    else:
        group_queue[person] = deque()
        group_queue[person].append(person)

def main():
    n=int(input())
    group={}
    group_queue={}
    for i in range(n):
        data=input().split()
        for token in data:
            group[token]=i
    while 1:
        data=input().split()
        if data[0]=="STOP":
            break
        elif data[0]=="ENQUEUE":
            enqueue(data[1],group,group_queue)
        else:
            first_key = next(iter(group_queue))
            print(group_queue[first_key].popleft())
            if not group_queue[first_key]:
                del group_queue[first_key]
if __name__=="__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251119151413546](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251119151413546.png)

用时：1.5h



### M04089: 电话号码

trie, http://cs101.openjudge.cn/practice/04089/

思路：

对输入数据先做长度大小排序，短的先输入，用多叉树存储

第一个树纯粹建树

后面的需要判断是否能够完全遍历某一条路径，倘若能，就不一致，倘若不能，就一致

代码：

```python
class TreeNode:
    def __init__(self, val):
        self.val = val
        self.child = []

def build(token,root):
    signal=0
    res=0
    if not token and not root.child:
        return 1
    if token and not root.child:
        return 1
    for j in range(len(root.child)):
        if token[0]==root.child[j].val:
            res=build(token[1:],root.child[j])
            signal=1
    if signal==0:
        root.child.append(TreeNode(token[0]))
        first(token[1:],root.child[-1])
        return 0
    return res

def first(token,root):
    if  not token:
        return
    root.child.append(TreeNode(token[0]))
    first(token[1:], root.child[-1])

def main():
    n=int(input())
    for _ in range(n):
        m=int(input())
        data=[]
        root=TreeNode('0')
        for i in range(m):
            data.append(input())
        res=0
        data.sort(key=len)
        for i in range(m):
            if i==0:
                first(data[i],root)
            else:
                res=build(data[i],root)
            if res==1:
                print("NO")
                break
        if res==0:
            print("YES")
if __name__=="__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251119172642512](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251119172642512.png)

用时：2h



### M3532.针对图的路径存在性查询I

disjoint set, 

思路：

用一个大小为n的数组来记录每个数所在的“层级”，对于给定的两个数，倘若在同一层级，是一致的，不在同一层级则不一致

代码

```python
class Solution:
    def pathExistenceQueries(self, n: int, nums: List[int], maxDiff: int, queries: List[List[int]]) -> List[bool]:
        rel=[0]*n
        for i in range(1,n):
            if nums[i]-nums[i-1]<=maxDiff:
                rel[i]=rel[i-1]
            else:
                rel[i]=rel[i-1]+1
        
        res=[]
        for u,v in queries:
            if rel[u]==rel[v]:
                res.append(True)
            else:
                res.append(False)
    
        return res
```



代码运行截图<mark>（至少包含有"Accepted"）</mark>

![image-20251120151438626](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251120151438626.png)

用时：1.5h



### M19943: 图的拉普拉斯矩阵

OOP, graph, implementation, http://cs101.openjudge.cn/pctbook/E19943/

要求创建Graph, Vertex两个类，建图实现。

思路：

先读取数据，记录每个顶点的度数，构建邻接矩阵，构建度数矩阵，计算拉普拉斯矩阵，最后输出结果

代码

```python
class Vertex:
    def __init__(self,id):
        self.id=id
        self.degree=0
        self.neighbors=[]

    def add_neighbor(self,neighbor_id):
        if neighbor_id not in self.neighbors:
            self.neighbors.append(neighbor_id)
            self.degree+=1

class Graph:
    def __init__(self,n):
        self.n=n
        self.vertices=[Vertex(i) for i in range(n)]
        self.adj_matrix=[[0]*n for _ in range(n)]
        self.degree_matrix = [[0] * n for _ in range(n)]

    def add_edge(self,u,v):

        self.adj_matrix[u][v]=1
        self.adj_matrix[v][u]=1

        self.vertices[u].add_neighbor(v)
        self.vertices[v].add_neighbor(u)

    def build_degree_matrix(self):
        for i in range(self.n):
            self.degree_matrix[i][i]=self.vertices[i].degree

    def ger_laplacian_matrix(self):
        self.build_degree_matrix()
        laplacian=[[0]*self.n for _ in range(self.n)]

        for i in range(self.n):
            for j in range(self.n):
                laplacian[i][j]=self.degree_matrix[i][j]-self.adj_matrix[i][j]

        return laplacian

    def print_laplacian_matrix(self):
        laplacian=self.ger_laplacian_matrix()

        for row in laplacian:
            print(' '.join(map(str,row)))

def main():
    n,m=map(int,input().split())

    graph=Graph(n)
    for _ in range(m):
        a,b=map(int,input().split())
        graph.add_edge(a,b)

    graph.print_laplacian_matrix()

if __name__=="__main__":
    main()
```



代码运行截图<mark>（至少包含有"Accepted"）</mark>





### T25353: 排队

http://cs101.openjudge.cn/pctbook/T25353/

思路：



代码：

```python

```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>



## 2. 学习总结和个人收获

<mark>如果发现作业题目相对简单，有否寻找额外的练习题目，如“数算2025fall每日选做”、LeetCode、Codeforces、洛谷等网站上的题目。</mark>

1.初步接触了图的写法和相关操作，发现图的创建具有非常大的灵活性

2.有时候会忘记使用树或图来解题，后面写题目的时候可以关注一下tag



