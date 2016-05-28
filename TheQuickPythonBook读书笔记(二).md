## 快速浏览

### Build-in类型

#### Number
Number类型包括Integer, Float, Double, Complex Number(复数), Boolean(False:0; True:1)

运算符包括: +, -, *, /(除), //(整除), **(求幂), %(取模)

内建函数:
- round: 取整
-ceil: 比参数大的最小整数值(需引入math包)

#### list(列表)
list使用[]来进行表示, 内部元素可以不同类型

list中元素遍历可以从前到后, 也可以从后到前. 比如:x[0]代表第一个元素, x[-1]获取最后一个元素, x[-2]获取倒数第二个元素

list元素范围获取通过 list[begin:end]这种方式获取. 注意:
1. begin包含, 但end不包含
2. 正数索引从头开始, 负数索引从尾开始
3. 不管begin,end索引是正数还是负数, 范围计算都是从begin到end的范围.
4. [:]代表截取整个list

举例: 
```
x = ["first", "second", "third", "fourth"]
print(x[-1:1])  ## []
print(x[1:-1])  ## ['second', 'third']
print(x[:2])  ## ['first', 'second']
print(x[:])  ## ["first", "second", "third", "fourth"]
```



list运算操作可使用+, -, *(会转换为类的操作符方法调用), 内置的操作符有del, reverse,sort等

#### tuple(元组)
tuple和list类似, 但它是不可变的(Immutable).(注意: tuple元素可以是可变的)

tuple使用()来表示,其一个主要用途是用作Dict的key集合

如果一个tuple只有一个元素, 需要在后面添加逗号(,), 用于区分括号优先级. 比如: x=(1,)

list通过tuple()内置函数可转换为tuple. tuple也可通过list()内置函数转换为List

#### string
string可使用' '," ",''' ''',""" """这些方式表示. 回车不影响string的切割.后两种方式一般用来注释

string也是不可变类.


#### dict(字典)
dict使用{}表示. 比如: {1: "one", 2: "two"}

dict的可以要求可以hash, 且一定是不可变类. 因此, list不能作为dict的key

#### set
set是无序的,不可重复的元素集合. 使用{}来表示. 比如: {1,2,3}

#### file
file代表文件.

``` python
f = open("myfile", "w")
f.write("First line with necessary newline character\n")
f.close()

f = open("myfile", "r")
line1 = f.readline()
f.close()

import os
print(os.getcwd())

os.chdir(os.path.join("c:","My Documents", "images"))
filename = os.path.join("c:", "My Documents", "test", "myfile")
```

### 控制流程语句

#### if-elif-else
```
if <bool-expression>:
    ...
elif <bool-expression>:
    ...
else
    ...
```
#### while
```
while <bool-expression>:
    .../break/continue
```

#### for
```
for <var> in <collection>:
    .../break/continue
```

### 函数定义
```
#定义
def <函数名> (形参...)
    {函数实现}
    [return var]

#调用
<函数名>(实参...)
```

函数定义形参可使用默认参数.默认参数设置从最后一个参数开始. 比如:
```
def funct2(x, y=1, z):  #error: 默认参数要从最后一个开始
    return x + 2 * y + z ** 2
```

形参中 *val 类似于Java中的 varargs..., 代表多余的可变参数 **<font color='red'>list (注意: 不是tuple)</font>** ; **val代表多余的可变dict参数. 比如:
```
>>> def funct3(x, y=1, z=1, *tup):
>>>     print((x, y, z) + tup)

>>> funct3(1, 2, 3, 4, 5, 6, 7, 8, 9)
(1, 2, 3, 4, 5, 6, 7, 8, 9)


>>> def funct4(x, y=1, z=1, **dictionary):
>>>     print(x, y, z, dict)
>>> funct4(1, 2, m=5, n=9, z=3)
1 2 3 {'n': 9, 'm': 5}
```

### exception
```
try :
    <可能抛出异常的语句块>
except <异常类型> as <异常变量>:
    <异常处理>
[else :
    <无异常情况的处理>
]
[finally:
    <finally处理>
]
```

### 模块
Python中, 一个文件即为一个模块

模块的引入方式为:
```
import <模块名>
<模块名>.<方法/变量等等>

from <模块名> import <对象>
```

在上述两种模块引入方式中, 建议使用后者, 这是由于:
- 前者会执行整个模块. 这有时候会引起奇怪的问题
- 最小化引入对象, 避免引入对象对现有对象的覆盖


通过imp.reload()可重新加载模块

在大型姓名中, 可将多个模块组织到package中, 类似于Java的包结构.

### 类
举例:
```
class Shape:    #类定义
    """Shape class: has method move"""
    def __init__(self, x, y):   #初始化方法.类似于构造函数
        self.x = x
        self.y = y

    def move(self, deltaX, deltaY):     #第一个参数为self的表示此方法为对象方法
        self.x = self.x + deltaX
        self.y = self.y + deltaY
```