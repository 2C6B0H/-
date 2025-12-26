# Assignment #C: 图 (2/4)

Updated 2329 GMT+8 Nov 24, 2025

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

### M909.蛇梯棋

bfs, https://leetcode.cn/problems/snakes-and-ladders/


思路：

先建立一个数值对应棋盘位置的镜像字典mir

再进行深度优先搜索，用一个visited的集合来记录已经访问过的位置，注意应该用最开始骰子投出数值加上原位置来记录，而不能用位置记录（因为后续可能会有其他路线通过梯子达到这个位置，如果用位置记录就会丢失这些路线），最终判断能否走到终点

代码：

```python
class Solution:
    def snakesAndLadders(self, board: List[List[int]]) -> int:
        def create_mir(board):
            n=len(board)
            tmp=1
            mir={}
            for i in range(n):
                if i%2==0:
                    for j in range(n):
                        mir[tmp]=(n-i-1,j)
                        tmp+=1
                else:
                    for j in range(n):
                        mir[tmp]=(n-i-1,n-j-1)
                        tmp+=1
            return mir


        mir=create_mir(board)
        tall=len(board)
        wide=len(board[0])
        n=tall
        maxin=tall*wide
        visited=set()
        visited.add(1)
        from collections import deque
        def bfs(mir,board):
            queue=deque()
            queue.append((1,0))
            while queue:
                cur,count=queue.popleft()
                for i in range(1,7):
                    cur_count=count+1
                    curr=cur+i
                    x,y=mir[curr]
                    if curr==maxin:
                        return cur_count
                    elif curr not in visited:
                        visited.add(curr)
                        if board[x][y]==-1:
                            queue.append((curr,cur_count))
                        else:
                            curr=board[x][y]
                            if curr==maxin:
                                return cur_count
                            x,y=mir[curr]
                            queue.append((curr,cur_count))
            return -1

        res=bfs(mir,board)
        return res
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251127140714863](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251127140714863.png)



### sy382: 有向图判环 中等

dfs, topological sort, https://sunnywhy.com/sfbj/10/3/382


思路：

先建图，每个节点包含自己的值和自己指向的另一个节点

判断有无环：

遍历所有的节点
1.若发现运动到了起点，则有环

2.若运动次数超过总边数或有一个节点只进不出，则该节点出发没找到环

代码：

```python
class Graph:
    def __init__(self,id):
        self.id=id
        self.target=[]

def check(start,cur,count,m):
        if start in cur.target:
            return 1
        elif not cur.target:
            return 0
        elif count>m:
            return 1
        else:
            for _dot in cur.target:
                res=check(start,_dot,count+1,m)
                if res==1:
                    return res
            return 0

def if_circle(dot,m):
    for i in range(len(dot)):
        start=dot[i]
        cur=dot[i]
        res=check(start,cur,0,m)
        if res==1:
            return res
    return 0
def main():
    data=input().split()
    n=int(data[0])
    m=int(data[1])
    dot=[]
    for i in range(n):
        dot.append(Graph(i))
    for i in range(m):
        data = input().split()
        tmp_dot = int(data[0])
        tmp2_target = int(data[1])
        dot[tmp_dot].target.append(dot[tmp2_target])
    res=if_circle(dot,m)
    if res==1:
        print("Yes")
    else:
        print("No")



if __name__=="__main__":
    main()

```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251127144542416](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251127144542416.png)



用时：40min

### M28046: 词梯

bfs, http://cs101.openjudge.cn/practice/28046/

思路：

建图方式：1.直接两两比较，时间复杂度过高  2.构建一个模式字典，相互匹配，在同一个模式中的单词有边相连，结果这个方式内存超了，所以最终没能AC

建图完成后广搜，用一个集合来存储已经经过的节点

代码：

```python
from collections import deque


class Graph:
    def __init__(self, word):
        self.word = word
        self.neighbor = []
        self.visited = 0
        self.pre = None


def create_optimized(words, n):
    word_graph = []
    for i in range(n):
        word_graph.append(Graph(words[i]))

    pattern_dict = {}

    for i in range(n):
        word = words[i]
        for j in range(4):
            pattern = word[:j] + '*' + word[j + 1:]
            if pattern not in pattern_dict:
                pattern_dict[pattern] = []
            pattern_dict[pattern].append(i)

    for pattern, indices in pattern_dict.items():
        for i in range(len(indices)):
            for j in range(i + 1, len(indices)):
                idx1, idx2 = indices[i], indices[j]
                word_graph[idx1].neighbor.append(word_graph[idx2])
                word_graph[idx2].neighbor.append(word_graph[idx1])

    return word_graph


def route(word_graph, index_start, index_end):
    if index_start == index_end:
        return [word_graph[index_start]]

    for node in word_graph:
        node.visited = 0
        node.pre = None

    queue = deque()
    word_graph[index_start].visited = 1
    queue.append(word_graph[index_start])

    found = False
    while queue:
        cur = queue.popleft()

        for neighbor in cur.neighbor:
            if neighbor.visited == 0:
                neighbor.visited = 1
                neighbor.pre = cur

                if neighbor == word_graph[index_end]:
                    found = True
                    break

                queue.append(neighbor)

        if found:
            break

    if not found:
        return None

    path = []
    cur = word_graph[index_end]
    while cur:
        path.append(cur)
        cur = cur.pre

    path.reverse()
    return path


def main():
    n = int(input())
    words = []
    for i in range(n):
        words.append(input().strip())

    data = input().split()
    start, end = data[0], data[1]

    index_start, index_end = -1, -1
    for i in range(n):
        if words[i] == start:
            index_start = i
        if words[i] == end:
            index_end = i


    if index_start == -1 or index_end == -1:
        print("NO")
        return

    if index_start == index_end:
        print(words[index_start])
        return

    word_graph = create_optimized(words, n)
    path = route(word_graph, index_start, index_end)

    if path is None:
        print("NO")
    else:
        path_words = [node.word for node in path]
        print(' '.join(path_words))


if __name__ == "__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251201181746237.png)

用时：3h

### M433.最小基因变化

bfs, https://leetcode.cn/problems/minimum-genetic-mutation/

思路：

基本上完全照搬上一题的思路，只是在搬运的过程要注意一些细节的调整

代码：

```python
class Solution:
    def minMutation(self, startGene: str, endGene: str, bank: List[str]) -> int:
        from collections import deque

        
        if startGene not in bank:
            bank.append(startGene)
        
        if endGene not in bank:
            return -1
        index_s=bank.index(startGene)
        index_e=bank.index(endGene)

        class Graph:
            def __init__(self, gene):
                self.gene = gene
                self.neighbor = []
                self.visited = 0
        
        def create(bank,n):
            gene_graph = []
            for i in range(n):
                gene_graph.append(Graph(bank[i]))

            pattern_dict = {}
            
            for i in range(n):
                gene = bank[i]
                for j in range(8):
                    pattern = gene[:j] + '*' + gene[j + 1:]
                    if pattern not in pattern_dict:
                        pattern_dict[pattern] = []
                    pattern_dict[pattern].append(i)

            for pattern, indices in pattern_dict.items():
                for i in range(len(indices)):
                    for j in range(i + 1, len(indices)):
                        idx1, idx2 = indices[i], indices[j]
                        gene_graph[idx1].neighbor.append(gene_graph[idx2])
                        gene_graph[idx2].neighbor.append(gene_graph[idx1])

            return gene_graph
        def count(gene_graph, index_s, index_e):
            for node in gene_graph:
                node.visited = 0
                
            queue = deque()
            gene_graph[index_s].visited = 1
            queue.append((gene_graph[index_s],0))
            while queue:
                cur,count = queue.popleft()
                for neighbor in cur.neighbor:
                    if neighbor.visited == 0:
                        neighbor.visited = 1                        
                        if neighbor == gene_graph[index_e]:
                            return count+1
                        
                        queue.append((neighbor,count+1))

            return -1
        gene_graph =create(bank,len(bank))    
        return count(gene_graph,index_s,index_e)



```



代码运行截图<mark>（至少包含有"Accepted"）</mark>

![image-20251201191228571](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251201191228571.png)

用时：1.5h



## 2. 学习总结和个人收获

<mark>如果发现作业题目相对简单，有否寻找额外的练习题目，如“数算2025fall每日选做”、LeetCode、Codeforces、洛谷等网站上的题目。</mark>

1.进一步熟悉图和广度优先算法的写法

2.这一次的题目不知道为什么调试用了很久，特别是中间的词梯，一会超时一会超内存，最终借助AI才能找到两全之法



