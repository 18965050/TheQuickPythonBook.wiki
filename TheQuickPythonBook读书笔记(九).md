## module
Python中的模块就是py文件, 模块名即文件名

名称空间(namespace)用于区分不同的对象,类似Java中的package

模块的引入方式有两种:
- import <模块名>[.<对象名>]: 这种情况下模块对象的引用可使用: `<模块名>.<对象名>`
- from <模块名> import <对象名>: 这种情况下模块对象的引用可直接使用 `<对象名>`


运行环境中修改了模块内容, 可通过
```
import imp
imp.reload(<模块名>)
```
这种方式重新加载模块

当采用 `from <模块名> import *` 这种方式时, 需要注意:
- 只会引入public对象, 以 `_` 或 `__` 开头的私有对象是不会引入的
- 如果两个模块有相同名称的对象, 后者会覆盖前者

### 模块搜索路径
模块搜索路径可通过如下方式
```
import sys
print(sys.path)
```
获取. 

### 设置模块位置
Python提供了三种方式来设置模块路径:
- 直接将模块放入搜索路径中
- 在搜索路径添加模块路径
- 使用.pth文件定义模块路径(推荐)

### 私有变量
通过`from ... import ...`这种方式只能引入public对象. 比如如下的例子:
```
#定义在modtest.py文件中
"""modtest: our test module"""
def f(x):
	return x

def _g(x):
	return x
a = 4
_b = 2


>>> from modtest import *
>>> f(3)
3
>>> _g(3)
Traceback (innermost last):
File "<stdin>", line 1, in ?
NameError: name '_g' is not defined
>>> a
4
>>> _b
Traceback (innermost last):
File "<stdin>", line 1, in ?
NameError: name '_b' is not defined
```
_g()函数和_b都不能通过这种方式访问. 但他们可以通过 `<模块名>.<对象名>` 这种方式访问. 

```
>>> import modtest
>>> modtest._b
2
>>> from modtest import _g
>>> _g(5)
5
```

### Scope Rule
Python 对象查找规则是: local(nonlocal)-->global-->__builtins__.

local namespace对应当前的模块, 函数,对象等等

global namespace对应其他模块, 交互的session等等

__builtin__ namespace对应 `__builtin__.py` 模块, 里面有(len, min, max, int,float, long, list, tuple, cmp, range str)等内建的对象

![scope-rule](attachment/img/9/scope-rule.png)
