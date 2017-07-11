## string
string本质上就是字符的序列

转义字符:

![转义字符](attachment/img/5/escape-character.png)

八进制使用'\'+3个数字表示, 十六进制使用'\x'来表示

Python3中默认使用的字符集为Unicode, Python2默认使用的字符集为ASCII

常用方法:
![string常用方法](attachment/img/5/string-method.png)


repr()和str(), 这两个全局方法都是返回对象的字符串表达. 前者是正式的字符串表达(formal string representation), 后者是非正规的(informal string representation). 

格式化: 使用format()方法
```
#通过位置参数格式化
>>> "{0} is the {1} of {2}".format("Ambrosia", "food", "the gods")
'Ambrosia is the food of the gods'

>>> "{{Ambrosia}} is the {0} of {1}".format("food", "the gods")
'{Ambrosia} is the food of the gods'

#通过名称格式化
>>> "{food} is the food of {user}".format(food="Ambrosia",
... user="the gods")
'Ambrosia is the food of the gods'

# format specifier
>>> "{0:10} is the food of gods".format("Ambrosia")
'Ambrosia is the food of gods'
>>> "{0:{1}} is the food of gods".format("Ambrosia", 10)
'Ambrosia is the food of gods'
>>> "{food:{width}} is the food of gods".format(food="Ambrosia", width=10)
'Ambrosia is the food of gods'
>>> "{0:>10} is the food of gods".format("Ambrosia")
' Ambrosia is the food of gods'
>>> "{0:&>10} is the food of gods".format("Ambrosia")
'&&Ambrosia is the food of gods'

# 使用%格式化
>>> "%s is the %s of %s" % ("Ambrosia", "food", "the gods")
'Ambrosia is the food of the gods'
```

## byte

## 推荐阅读
**关于python2和3在字符编码处理的区别, 推荐如下两篇文章: **
[PYTHON编码的前世今生](http://python.jobbole.com/86578/ "PYTHON编码的前世今生")

[Python2和Python3之间关于字符串编码处理的差别](http://blog.csdn.net/yanghuan313/article/details/63262477 "Python2和Python3之间关于字符串编码处理的差别")
