## 流程控制

### while
```
while condition:
	body
else:
	post-code
```
else部分是可选的.表示当while条件不满足时执行. 当没有break语句时, 上述语法相当于
```
while condition:
	body
post-code
```

当while语句内部有break跳出后, **<font color='red'>else部分也不执行</font>**

### if-elif-else
```
if condition1:
	body1
elif condition2:
	body2
...
elif condition(n-1):
	body(n-1)
else
	
```

### for-loop
```
for item in sequence:
	body
else:
	post-code
```

range函数: 用于生成一个index序列

enumerate函数: 返回(index, item) tuple

zip函数: 将多个集合中的元素按顺序进行打包成tuple
```
>>> x = [1, 2, 3, 4]
>>> y = ['a', 'b', 'c']
>>> z = zip(x, y)
>>> list(z)
[(1, 'a'), (2, 'b'), (3, 'c')]
```

unpack方式使用:
```
somelist = [(1, 2), (3, 7), (9, 5)]
result = 0
for t in somelist:
	result = result + (t[0] * t[1])

for x, y in somelist:
	result = result + (x * y)
```

comprehension: 
格式:
```
# 返回list
new_list = [expression for variable in old_list if expression]

#返回dict
new_dict = {expression:expression for variable in list if expression}
```

举例:
```
>>> x = [1, 2, 3, 4]
>>> x_squared = [item * item for item in x if item > 2]
>>> x_squared
[9, 16]

>>> x = [1, 2, 3, 4]
>>> x_squared_dict = {item: item * item for item in x}
>>> x_squared_dict
{1: 1, 2: 4, 3: 9, 4: 16}
```

### compound 语句
Python允许通过分号(;)将多条语句放在一行中.

### Boolean值
Python中Boolean值类似于C中对boolean值的判断.规则如下:
- The numbers 0, 0.0, and 0+0j are all False; any other number is True.
- The empty string "" is False; any other string is True.
- The empty list [] is False; any other list is True.
- The empty dictionary {} is False; any other dictionary is True.
- The empty set set() is False; any other set is True.
- The special Python value None is always False.

### 比较运算符
Python支持  `min<var<max` 这种写法. 

`is` 运算符用于判断两个对象是否相同, 而不仅仅是值是否相同