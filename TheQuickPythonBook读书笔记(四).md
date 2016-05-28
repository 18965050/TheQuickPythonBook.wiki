## list, tuple和set

### list
list类似于数组(array), 但其中的元素可以不同类型

list index从0开始, n-1代表最后一个元素. 也可以从最后一个元素开始(-1)

```
x=[1,]
y=['a','b']

print(x+y)  #加好用于list操作
[1, 'a', 'b']

x.append(y) #append用于数组元素操作
print(x)
[1, ['a', 'b']]
```

list对象方法:
- +: list操作, 返回一个新的list

- *: 扩展给定list元素到n倍. 一般用于list初始化

- append: list中元素添加

- insert: 在指定位置插入一个新的元素

- del: 删除数组中的某个元素

- remove: 删除list中指定的元素(注意: 不是指定位置. 不是insert相反的操作)

- sort: 排序. 要求所有元素都是可相互比较的, 因此如下

    ```
    [1, 2, 'hello', 3].sort()   #string和number不能相互比较, 会抛出异常
    ```

    sort方法有个参数key, 可用于自定义排序规则. 比如:

    ```
    word_list.sort(key=compare_num_of_chars)    #compare_num_of_chars为方法名
    ```

    可以使用全局的sorted()方法来进行排序

- in/not in 关键字: 判断元素释放在list中

- min/max: 获取最小/最大值

- index: 返回某个元素所在位置

- count: 返回某个元素出现的次数

#### nest list和深拷贝
list中的元素还是list,称之为nest list

[begin:end], [list1]+[list2], [list1]*n 这几种方式称之为浅拷贝(shadow copy), 使用copy.deepcopy来实现深拷贝
```
>>> import copy
>>> deep = copy.deepcopy(original)
```

### tuple
tuple的绝大多数操作和list一样. 使用tuple需要注意:

- 单元素的tuple需要添加逗号(,), 用于和分组区分

- tuple本身是不能变更的, 比如不能更改tuple中的元素. 但tuple元素可以是可变的, 比如是list, dect等等

- pack和unpack. tuple的小括号可以去掉, 比如:

    ```
    a,b,c=1,2,3     #等价于 (a,b,c)=(1,2,3); a=1, b=2,c=3
    ```

list和tuple之间可通过list()或tuple()全局方法进行转换

### set
set使用{}来表示, 要求元素能hash, unique和immutable. 因此int, string, tuple等可以作为set元素, 但list, dict, set都不能作为set元素

set本身是可变的, 因此不能作为set元素. 可通过fronzenset()全局函数将set转换为不可变元素.