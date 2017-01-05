## function
```
def name(parameter1, parameter2, . . .):
	"""docstring"""			#可通过 "<函数名>.__doc__" 获取
	body
```

### 参数调用
Python函数定义时可使用默认参数, 默认参数要求从最后一个开始往前. 
Python提供了三种可选的参数调用方案:
- 位置参数
- 名称参数:在函数调用时通过指定`参数名=值`的格式实现
-  可变参数: 使用`*`或`**`来表示位置参数或名称参数的函数调用

Python中参数传递都是传引用,而不是值. 这对于不可变参数, 是不会修改实参的. 但可变参数会修改实参. 

### local, nonlocal, global变量
这3个关键词用于变量的作用域.
- local: 指函数内部的变量作用域
- nonlocal: 指闭包作用域
- global: 全局作用域

```
g_var = 0
nl_var = 0
print("top level-> g_var: {0} nl_var: {1}".format(g_var, nl_var))	# top level-> g_var: 0 nl_var: 0

def test():
    nl_var = 2
    print("in test-> g_var: {0} nl_var: {1}".format(g_var, nl_var))	# in test-> g_var: 0 nl_var: 2

    def inner_test():
        global g_var
        nonlocal nl_var
        g_var = 1
        nl_var = 4
        print("in inner_test-> g_var: {0} nl_var: {1}".format(g_var,nl_var))	# in inner_test-> g_var: 1 nl_var: 4

    inner_test()
    print("in test-> g_var: {0} nl_var: {1}".format(g_var, nl_var))	# in test-> g_var: 1 nl_var: 4
    
test()
print("top level-> g_var: {0} nl_var: {1}".format(g_var, nl_var))	# top level-> g_var: 1 nl_var: 0
```

### 函数变量
不同于其他语言(比如Java等), 函数在Python中是一等公民, 可以直接将函数名作为对象使用. 
```
>>> def f_to_kelvin(degrees_f):
...     return 273.15 + (degrees_f - 32) * 5/9.0
...
>>> def c_to_kelvin(degrees_c):
...     return 273.15 + degrees_c
...
>>> abs_temperature = f_to_kelvin
>>> abs_temperature(32)
273.14999999999998
>>> abs_temperature = c_to_kelvin
>>> abs_temperature(0)
273.14999999999998
>>> t = { 'FtoK':f_to_kelvin, 'CtoK':c_to_kelvin }
>>> t['FtoK'](32)
273.14999999999998
>>> t['CtoK'](0)
273.14999999999998
```

### lambda表达式
lambda表达式即为匿名函数. 
```
lambda <函数参数>: 函数体
```

### generator函数
generator函数用于迭代器中, 使用yield生成结果. 
```
>>> def four():
...     x = 0
...     while x < 4:
...         print("in generator, x =", x) 
...         yield x
...         x += 1
... 
>>> for i in four():
...     print(i)
...
in generator, x = 0
0
in generator, x = 1
1
in generator, x = 2
2
in generator, x = 3
3
```

generator函数还可用于判断某个值是否在generator返回值中. 比如:
```
>>> 2 in four()
in generator, x = 0
in generator, x = 1
in generator, x = 2
True
>>> 5 in four()
in generator,   x   =   0
in generator,   x   =   1
in generator,   x   =   2
in generator,   x   =   3
True
```

### decorator函数
decorator函数用于装饰另一个函数, 其参数为被装饰的函数. 
```
def decorate(func):
    print("in decorate function, decorating", func.__name__)
    def wrapper_func(*args):
        print("Executing", func.__name__)
        return func(*args)
    return wrapper_func

def myfunction(parameter):
    print(parameter)

>>> myfunction = decorate(myfunction)	
in decorate function, decorating myfunction

>>> myfunction("hello")	
Executing myfunction
hello
```

Python对于decorator函数提供了一种语法糖, 使用方式为:
- 定义decorator函数
- 对被装饰函数添加@<装饰函数名>. 这种方式相当于上例中的 `myfunction = decorate(myfunction)`	
