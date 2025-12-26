# Assignment #9: Mock Exam立冬

Updated 1856 GMT+8 Nov 7, 2025

2025 fall, Complied by <mark>同学的姓名、院系</mark>



>**说明：**
>
>1. Nov⽉考： AC6<mark>（请改为同学的通过数）</mark> 。考试题⽬都在“题库（包括计概、数算题目）”⾥⾯，按照数字题号能找到，可以重新提交。作业中提交⾃⼰最满意版本的代码和截图。
>
>2. 解题与记录：对于每一个题目，请提供其解题思路（可选），并附上使用Python或C++编写的源代码（确保已在OpenJudge， Codeforces，LeetCode等平台上获得Accepted）。请将这些信息连同显示“Accepted”的截图一起填写到下方的作业模板中。（推荐使用Typora https://typoraio.cn 进行编辑，当然你也可以选择Word。）无论题目是否已通过，请标明每个题目大致花费的时间。
>
>3. 提交安排：提交时，请首先上传PDF格式的文件，并将.md或.doc格式的文件作为附件上传至右侧的“作业评论”区。确保你的Canvas账户有一个清晰可见的本人头像，提交的文件为PDF格式，并且“作业评论”区包含上传的.md或.doc附件。
> 
>4. 延迟提交：如果你预计无法在截止日期前提交作业，请提前告知具体原因。这有助于我们了解情况并可能为你提供适当的延期或其他帮助。  
>
>请按照上述指导认真准备和提交作业，以保证顺利完成课程要求。





## 1. 题目

### M02255: 重建二叉树

http://cs101.openjudge.cn/practice/02255/

思路：

考试的时候不知道sys输入怎么写，于是用input，但是似乎在这题不能用，一直runtime error 回去后调整成sys标准输入就没问题了

代码

```python
class TreeNode:
    def __init__(self,val):
        self.val = val
        self.left = None
        self.right = None

def build(pre,mid):
    if len(pre)==1:
        return TreeNode(pre[0])
    if not pre:
        return None
    node=TreeNode(pre[0])
    mid_apart=mid.split(node.val)
    mid_left=mid_apart[0]
    mid_right=mid_apart[1]
    pre_left=pre[1:len(mid_left)+1]
    pre_right=pre[len(mid_left)+1:]


    node.left=build(pre_left,mid_left)
    node.right=build(pre_right,mid_right)

    return node
def postorder(res,node):
        if not node:
            return

        postorder(res,node.left)
        postorder(res,node.right)
        res.append(node.val)

def main():
    import  sys
    data=sys.stdin.read().split()
    length=len(data)
    i=0
    while i <length:

        pre=data[i]
        mid=data[i+1]
        root=build(pre,mid)
        res=[]
        postorder(res,root)
        print(''.join(res))
        i+=2

if __name__ == '__main__':
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251108170939432](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251108170939432.png)



### M02774: 木材加工

http://cs101.openjudge.cn/practice/02774/

思路：

二分查找；考试的时候一直“runtime error”，检查后发现是因为少了一种特判：如果count函数中出现tar==0的情况就会有问题，还有就是二分查找的边界取值错误，应该取所有原木的最大值而非随意地取一个

代码

```python
def count(log,tar):
    if tar==0:
        return 0
    res=0
    for i in log:
            res+=i//tar
    return res

def search(log,k):
    left=1
    right=max(log)
    result=0

    while left<=right:
        mid=(left+right)//2
        if count(log,mid)>=k:
            left=mid+1
            result=mid
        else:
            right=mid-1
    return result

def main():
    import sys
    data=sys.stdin.read().split()
    n=int(data[0])
    k=int(data[1])
    log=[]
    for i in range(2,2+n):
        log.append(int(data[i]))
    res=search(log,k)
    print(res)


if __name__ == '__main__':
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251108171059788](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251108171059788.png)



### M02788: 二叉树（2）

http://cs101.openjudge.cn/practice/02788/

思路：

考试时唯一一道AC的，纯粹的数学计算能够避免超时和超内存

代码

```python
import math
def count(m,n):
    level=int(math.log(n/m,2))
    res=2**level-1
    if n-m*2**level<2**level:
        res+=n-m*2**level+1
    else:
        res+=2**level
    return res
def main():
    while True:
        data=input().split(' ')
        if data==['0','0']:
            break
        m=int(data[0])
        n=int(data[1])

        res=count(m,n)
        print(res)


if __name__ == '__main__':
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251108171142921](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251108171142921.png)



### M04081: 树的转换 

http://cs101.openjudge.cn/practice/04081/


思路：



代码

```python
def tree_conversion(s):
    stack = [(0, 0, 0)]
    h1 = 0
    h2 = 0

    for c in s:
        if c == 'd':
            parent_depth, parent_binary_depth, parent_child_count = stack[-1]

            rank = parent_child_count

            stack[-1] = (parent_depth, parent_binary_depth, parent_child_count + 1)

            new_depth = parent_depth + 1
            new_binary_depth = parent_binary_depth + 1 + rank

            stack.append((new_depth, new_binary_depth, 0))

            h1 = max(h1, new_depth)
            h2 = max(h2, new_binary_depth)

        else:
            stack.pop()

    return h1, h2


def main():
    s = input().strip()
    h1, h2 = tree_conversion(s)
    print(f"{h1} => {h2}")


if __name__ == "__main__":
    main()
```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>

![image-20251110210516228](C:\Users\asus\AppData\Roaming\Typora\typora-user-images\image-20251110210516228.png)



### M04117: 简单的整数划分问题

dfs, dp, http://cs101.openjudge.cn/practice/04117/

思路：



代码

```python

```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>





### M04137:最小新整数

monotonous-stack, http://cs101.openjudge.cn/practice/04137/

思路：



代码

```python

```



代码运行截图 <mark>（至少包含有"Accepted"）</mark>





## 2. 学习总结和收获

考试时出现比较多的“runtime error”问题，主要原因有：

1，特判的情况考虑不够周全

2.输入的格式有问题（不定行输入没有掌握）



