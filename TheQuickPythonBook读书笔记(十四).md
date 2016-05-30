## test

### 使用assert
assert 依赖Python内部的 `__debug__` 内建变量. 此变量默认为True, 可通过PYTHONOPTIMIZE或-O来将此值设置为False. 这样, 当assert判断为False时, 不会抛出AssertionError

### doctest
这是python特有的一种测试方式. 通过doc(""" """)方式来测试

### unittest
![unittest](attachment/img/14/unit-test.png)


### from python 2.x to 3.x

![python-2-to-3](attachment/img/14/python-2-to-3.png)

使用 2to3 工具
