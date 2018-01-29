## Regex

```python
import re
regexp = re.compile("hello")
count = 0
file = open("textfile", 'r')
for line in file.readlines():
    if regexp.search(line):
        count = count + 1
file.close()
print(count)
```

### raw string
Python中, raw string是指r或R为前缀的string. raw string不会对字符串中的特殊字符(\t, \n等)进行处理. 比如:
```python
r"Hello"
r"""\tTo be\n\tor not to be"""
r'Goodbye'
r'''12345'''
```

上述例子中,除了第二个, 其余raw string都和普通string一致. 

## Package
package对应目录, 里面包括很多模块(文件). 

当package被加载时, package目录下的`__init__.py`文件会被执行

对package中对象的引入有两种方式:
- 通过 `import <parckageName>.<subpackName>...<moduleName>` 这种方式, 这样在具体使用模块对象时前面还需带入前缀

	```python
	import chapter18.mathproj.comp.numeric.n2
	chapter18.mathproj.comp.numeric.n2.h()
	```
- 通过 `from  <parckageName>.<subpackName>...<moduleName> import <对象名>` 这种方式, 这样在具体使用模块对象时前面不需要带入前缀

	```python
	from chapter18.mathproj.comp.numeric.n2 import h
	h()
	```

当需要引入父目录或同级模块对象时, 还可以使用点号(.)来实现, 比如:
```python
from ... import version		#父目录的父目录的父目录
from . n2 import h      #同级目录n2
```
这种方式有个限制. 就是对于module文件中有判断__name__是否为__main__时, 此判断会失效. 

`__init__.py`文件的作用:

- 用于区分这是个python package还是个目录

- 起一些特殊的限制作用. 比如:
	- `__all__`: 这个专门用于 `from <packageName>... import *` 语句中, 会将__all__中定义的包或模块加载进来. 如果不定义,则什么也不做

## 数据类型即为对象
Python中任何类型都来自于type
```python
print(type(5))		#int
print(int)			#int
res=type(5)
print(type(res))	#type
```

- `__class__`: 用在实例上, 返回类名称
- `__bases__`: 用在类上, 返回直接父类
- `__name__`: 用在类上, 返回类名称string表示

```python
class A:
    pass

class B(A):
    pass

class C:
    pass

class D(B,C):
    pass

d=D()
print(d.__class__)				#<class '__main__.D'>
print(D.__class__)				#type 等价于type(D)
print(D.__bases__)				#(<class '__main__.B'>, <class '__main__.C'>)
print(d.__class__.__bases__)	#等价于D.__bases__
print(D.__name__)				#D
```


- isinstance(ins, cls): 判断ins是否为cls的对象,包括父类

- issubclass(cls1,cls2): 判断cls1是否为cls2的子类

```python
class C:
    pass

class D:
    pass

class E(D):
    pass

x = 12
c = C()
d = D()
e = E()
print(isinstance(x, E))		#False
print(isinstance(c, E))		#False
print(isinstance(e, E))		#True
print(isinstance(e, D))		#True
print(isinstance(d, E))		#False

y = 12
print(isinstance(y, type(5)))	#True
print(issubclass(C,D))			#False
print(issubclass(E,D))			#True
print(issubclass(D,D))			#True
print(issubclass(e.__class__,D))	#True
```

### Duck Type
`if it walks like a duck and quacks like a duck, it probably is a duck`

## 高级对象特性
- 特定方法
	- `__str(self)__`: 类似于Java的toString()方法
	- `__getitem__(self, index)/__setitem(self, index, ele)`: 将对象包装成具有数组访问的特性. x[index]会触发 `__getitem__()` 方法调用, x[index]=var 会触发 `__setitem__()` 方法调用


### metaclass
通过type创建类:
```
class Spam:
    def __init__(self, x):
        self.x = x

    def show(self):
        print(self.x)

def init(self, x):
    self.x = x
def show(self):
    print(self.x)

Spam = type("Spam", (object,), {'__init__': init, 'show': show})

d=Spam("3")
d.show()
```

### 抽象类
使用abc.ABCMeta, abc.abstractmethod