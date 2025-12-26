# Assignment #A: 递归回溯、🌲 (3/4)

Updated 2203 GMT+8 Nov 3, 2025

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

### T51.N皇后

backtracking, https://leetcode.cn/problems/n-queens/

思路：

和八皇后基本上完全一样

代码：

```python
class Solution:
    def solveNQueens(self, n: int) -> List[List[str]]:
        def is_safe(row, col, board):
            for i in range(row):
                if board[i][col] == 'Q':
                    return False
            
            i, j = row - 1, col - 1
            while i >= 0 and j >= 0:
                if board[i][j] == 'Q':
                    return False
                i -= 1
                j -= 1
            
            i, j = row - 1, col + 1
            while i >= 0 and j < n:
                if board[i][j] == 'Q':
                    return False
                i -= 1
                j += 1
            
            return True
        
        def backtrack(row, board, solutions):
            if row == n:
    
                solution = []
                for r in range(n):
                    solution.append(''.join(board[r]))
                solutions.append(solution)
                return
            
            for col in range(n):
                if is_safe(row, col, board):
                    board[row][col] = 'Q'
                    backtrack(row + 1, board, solutions)
                    board[row][col] = '.'
    
        board = [['.' for _ in range(n)] for _ in range(n)]
        solutions = []
        backtrack(0, board, solutions)
        return solutions
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251117183208262](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251117183208262.png)



### M22275: 二叉搜索树的遍历

http://cs101.openjudge.cn/practice/22275/


思路：

第一个数为根节点，往后第一个比根节点大的数就是右子树的开始

代码：

```python
class TreeNode:
    def __init__(self,val):
        self.val = val
        self.left = None
        self.right = None

def pre_build(data):
    if len(data)==0:
        return None
    node=TreeNode(data[0])
    apart=0
    if len(data)==1:
        return node
    for i in range(len(data)):
        if int(data[i])>int(data[0]):
            apart=i
            break
    if apart==0:
        apart=len(data)
    node.left=pre_build(data[1:apart])
    node.right=pre_build(data[apart:])

    return node

def post_order(node):
    if not node:
        return []
    res=[]
    res.extend(post_order(node.left))
    res.extend(post_order(node.right))
    res.append(node.val)
    return res

def main():
    n=int(input())
    data=input().split()
    root=pre_build(data)
    res=post_order(root)
    print(' '.join(map(str,res)))


if __name__=="__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251117183333543](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251117183333543.png)



### M25145: 猜二叉树（按层次遍历）

http://cs101.openjudge.cn/practice/25145/

思路：

中序加后序先递归建树，再利用双端队列层序遍历

代码：

```python
class TreeNode:
    def __init__(self,val):
        self.val = val
        self.left = None
        self.right = None

def build(mid,post):
    if len(mid)==1:
        return TreeNode(mid[0])
    if not mid:
        return None
    node=TreeNode(post[-1])
    mid_apart=mid.split(node.val)
    mid_left=mid_apart[0]
    mid_right=mid_apart[1]
    post_left=post[0:len(mid_left)]
    post_right=post[len(mid_left):len(post)-1]


    node.left=build(mid_left,post_left)
    node.right=build(mid_right,post_right)

    return node
def row(node):
    if not node:
        return []
    from collections import deque
    queue = deque()
    res = []
    queue.append(node)
    while queue:
        tmp = []
        for i in range(len(queue)):
            token = queue.popleft()
            tmp.append(token.val)
            if token.left:
                queue.append(token.left)
            if token.right:
                queue.append(token.right)
        res.extend(tmp)
    return res

def main():
    n=int(input())
    for i in range(n):
        mid=input()
        post=input()
        root=build(mid,post)
        res=row(root)
        print(''.join(map(str,res)))


if __name__ == '__main__':
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251117183506294](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251117183506294.png)



### T20576: printExp（逆波兰表达式建树）

http://cs101.openjudge.cn/practice/20576/

思路：



代码

```python

```



代码运行截图<mark>（至少包含有"Accepted"）</mark>





### T04080:Huffman编码树

greedy, http://cs101.openjudge.cn/practice/04080/

思路：

用堆存储给定数据，每次弹出最小的两个值，将这两个值的和放回堆中，结果就是每次计算结果的求和

代码

```python
def main():
    n=input()
    data=input().split()
    data_int=list(map(int,data))
    import heapq
    heapq.heapify(data_int)
    res=0
    for i in range(int(n)-1):
        cur=heapq.heappop(data_int)+heapq.heappop(data_int)
        res+=cur
        heapq.heappush(data_int,cur)
    print(res)


if __name__=="__main__":
    main()
```



代码运行截图<mark>（至少包含有"Accepted"）</mark>

![image-20251117192303956](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251117192303956.png)



### M04078: 实现堆结构

http://cs101.openjudge.cn/practice/04078/

要求手搓堆实现。

思路：



代码：

```python

```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>



## 2. 学习总结和个人收获

<mark>如果发现作业题目相对简单，有否寻找额外的练习题目，如“数算2025fall每日选做”、LeetCode、Codeforces、洛谷等网站上的题目。</mark>

1.最近期中周有些疏于数算的学习了，后面要多花点时间

2.第一次接触堆这个数据结构，感觉还挺好用的



