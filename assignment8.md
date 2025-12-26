# Assignment #8: 🌲 (2/3)

Updated 2223 GMT+8 Oct 27, 2025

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

### E108.将有序数组转换为二叉搜索树

https://leetcode.cn/problems/convert-sorted-array-to-binary-search-tree/

思路：

给定严格递增的数组，则可以递归实现：取中间的值为根节点，左右两个子数组构成两个子树

代码：

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def sortedArrayToBST(self, nums: List[int]) -> Optional[TreeNode]:
        
        def biuld(nums):
            if len(nums)==0:
                return None

            mid=len(nums)//2
            root=TreeNode(nums[mid])
            root.left=biuld(nums[0:mid])
            root.right=biuld(nums[mid+1:])
            return root

        return biuld(nums)
            
        
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251029143919644](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251029143919644.png)



用时：20min

### M07161: 森林的带度数层次序列存储

tree, http://cs101.openjudge.cn/practice/07161/


思路：

一方面用双端队列存储“当前”节点，一方面遍历给定的数组，通过宽度优先搜索得到树

代码：

```python
from collections import deque

class TreeNode:
    """多叉树节点类"""

    def __init__(self, val=None, children=None):
        self.val = val
        self.child = []


def build(line):

    queue=deque()

    root_val=line[0]
    root_num=int(line[1])
    root=TreeNode(root_val)
    index=2

    queue.append((root,root_num))

    while queue and index<len(line):
        cur,cur_num=queue.popleft()
        for i in range(int(cur_num)):
            child_val=line[index]
            child_num=line[index+1]
            child=TreeNode(child_val)
            cur.child.append(child)
            queue.append((child,child_num))
            index+=2

    return root

def post_order(root):
    result=[]

    for child in root.child :
        result.extend(post_order(child))
    result.append(root.val)

    return result

def main():
    n=int(input())
    res=[]
    for i in range(n):
        line=input().split()
        root=build(line)
        res.extend(post_order(root))
    print(' '.join(map(str,res)))


if __name__=="__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251030212422050](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251030212422050.png)



用时：2.5h

### M27928: 遍历树

 adjacency list, dfs, http://cs101.openjudge.cn/practice/27928/

思路：

由于题目给的顺序比较独特，不方便直接建树，因此转而采用字典来实现树的操作：键为根节点，键值为子节点

具体遍历则是用深度优先搜索实现：将一个键和他的键值放在一个列表里面，排序后对每个元素判断，若是根节点就加到结果中，若不是则递归

代码：

```python
def traverse(child_dict,root):
    data= [root]
    data.extend(child_dict[root])
    data.sort()

    res=[]
    for i in data:
        if i!=root:
            res.extend(traverse(child_dict,i))
        else:
            res.append(i)
    return res

def main():
    n=int(input())
    child_dict={}
    all_nodes =set()
    child_nodes = set()

    for i in range(n):
        line=input().split()

        child_nodes.update(map(int,line[1:]))
        all_nodes.update(map(int,line[:]))

        child=list(map(int,line[1:]))

        node_val=int(line[0])

        child_dict[node_val]=child

    root_val=all_nodes-child_nodes
    res=traverse(child_dict,root_val.pop())

    print('\n'.join(map(str,res)))




if __name__=="__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251031145458958](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251031145458958.png)



用时：2h

### M129.求根节点到叶节点数字之和

dfs, https://leetcode.cn/problems/sum-root-to-leaf-numbers/

思路：

利用深搜，用一个变量传递所有遍历过的节点构成的值，将该值乘10再加当前节点的值就是新的值，随后作为参数传到后面。

代码

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def sumNumbers(self, root: Optional[TreeNode]) -> int:
        import math
        def num(node,cur):
            if not node.left and not node.right:
                return cur*10+node.val

            res=cur*10+node.val

            if not node.left and node.right:
                return num(node.right,res)
            
            if not node.right and node.left:
                return num(node.left,res)
            
            return num(node.left,res)+num(node.right,res)
        ans=num(root,0)
        return ans
            

            
        
```



代码运行截图<mark>（至少包含有"Accepted"）</mark>

![image-20251103194331068](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251103194331068.png)

用时：2h

### M24729: 括号嵌套树

dfs, stack, http://cs101.openjudge.cn/practice/24729/

思路：

递归，用栈辅助判断括号内外

代码

```python
class TreeNode:
     def __init__(self,val):
         self.val=val
         self.child=[]

def build(data):
    if len(data)==1:
        node=TreeNode(data[0])
        return node
    node_val = data[0]
    stack = []
    child_complete=data[2:len(data)-1]


    node=TreeNode(node_val)
    index=0
    cur_data=[]
    for item in child_complete:
        if item=='(' :
            stack.append('(')
            cur_data.append(item)
        elif item==')' :
            stack.pop()
            cur_data.append(item)
        elif item!='(' and item!=',':
            cur_data.append(item)
        elif item==',' and stack:
            cur_data.append(item)
        elif item==',' and not stack:
            node.child.append(build(cur_data))
            index+=1
            cur_data=[]
    if cur_data:
        node.child.append(build(cur_data))
    return node

def pre(node):
    if not node:
        return []
    res=[node.val]
    for i in node.child:
        res.extend(pre(i))
    return res


def post(node):
    if not node:
        return []
    res = []
    for i in node.child:
        res.extend(post(i))
    res.append(node.val)
    return res


def main():
    data=input()
    root=build(data)
    pre_=pre(root)
    post_=post(root)

    print(''.join(map(str,pre_)))
    print(''.join(map(str,post_)))


    return
if __name__=="__main__":
    main()

```



代码运行截图<mark>（至少包含有"Accepted"）</mark>

![image-20251103213036190](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251103213036190.png)



用时：2h

### T02775: 文件结构“图”

tree, http://cs101.openjudge.cn/practice/02775/

思路：



代码：

```python

```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>



## 2. 学习总结和个人收获

<mark>如果发现作业题目相对简单，有否寻找额外的练习题目，如“数算2025fall每日选做”、LeetCode、Codeforces、洛谷等网站上的题目。</mark>



1.经过树相关题目的练习，对树相关操作更加熟悉。

2.对于递归间值传递的操作经常会出问题，括号嵌套树和遍历树两道题目展示了不同的递归间值传递方式，有所启发。

3.期中没有太多时间写题目

