## 类

```python
#定义
class MyClass:
	body

#实例化
instance = MyClass()
```

和JavaScript类似, Python类中的成员变量可以动态定义
```python
class Circle:
	pass

my_circle = Circle()
my_circle.radius = 5
```

`__init__(self, *args)` 方法是类对象创建的初始化方法, 一般用于成员变量的初始化
`__del__(self)` 方法在类销毁时调用, 用于对象释放

python中, 实例变量引用一定通过 `<实例>.<实例变量>` 这种方式, 前面不加 `<实例>.` 表示本地变量

实例方法: 类的实例方法第一个参数为self

### python类属性/方法查找规则
1. 在instance域中查找有没有这个属性/方法
2. 如果在instance域中没有找到这属性/方法, 在instance对应的class域中查询
3. 如果在class域中没有找到, 在其父类中查询
4. 在如上的三个域中某个域一旦找到, `instance.method(arg1, arg2, . . .)` 会被转换成 `class.method(instance,arg1, arg2, . . .)` 并执行

![类查询规则](attachment/img/12/class-scope-rule.png)

### 实例变量和类变量
实例变量指的是实例(self)的变量, 类变量是在类(class)中直接定义的变量, 类变量对所有类的实例共享. 

```python
class Circle:
    pi = 3.14159		#类变量
    def __init__(self, radius):
        self.radius = radius	#实例变量

    def area(self):
        return self.radius * self.radius * Circle.pi     #Circle.pi不能写成pi, 但可以写成self.__class__.pi

circle=Circle(5)
print(circle.area())
```

**<font color="red">注意: 如果对实例的属性进行修改, 不会影响到类的属性.</font>**

```python
c1 = Circle(1)
c1.pi = 3.14	#实例属性修改
c1.pi			# 3.140000000000001, 实例属性变化
Circle.pi		# 3.1415899999999999, 类属性不变
``` 

### 静态方法(static method)
python中, 对类方法添加@staticmethod 装饰头, 可将此方法变为静态方法.
- 静态方法没有self参数
- 静态方法通过类名直接调用

	```python
	"""circle module: contains the Circle class."""
	class Circle:
	    """Circle class"""
	    # Variable containing a list of all circles which have been created.
	    all_circles = []
	    pi = 3.14159
	    def __init__(self, r=1):
	        """Create a Circle with the given radius"""
	        self.radius = r
	        self.__class__.all_circles.append(self)
	    def area(self):
	        """determine the area of the Circle"""
	        return self.__class__.pi * self.radius * self.radius
	    
	    @staticmethod
	    def total_area():
	        total = 0
	        for c in Circle.all_circles:
	            total = total + c.area()
	        return total
	
	```

### 类方法(class method)
python中, 对类方法添加@classmethod 装饰头, 可将此方法变为类方法.
- 类方法第一个参数代表类(cls)
- 类方法通过类名直接调用

	```python
	"""circle module: contains the Circle class."""
	class Circle:
	    """Circle class"""
	    # Variable containing a list of all circles which have been created.
	    all_circles = []
	    pi = 3.14159
	    def __init__(self, r=1):
	        """Create a Circle with the given radius"""
	        self.radius = r
	        self.__class__.all_circles.append(self)
	    def area(self):
	        """determine the area of the Circle"""
	        return self.__class__.pi * self.radius * self.radius
	    
	    @classmethod
	    def total_area(cls):
	        total = 0
	        for c in cls.all_circles:
	            total = total + c.area()
	        return total
	
	```

### 继承
```python
class Square:
    def __init__(self, side=1, x=0, y=0):
        self.side = side
        self.x = x
        self.y = y

class Circle:
    def __init__(self, radius=1, x=0, y=0):
        self.radius = radius
        self.x = x
        self.y = y

class Shape:
    def __init__(self, x, y):
        self.x = x
        self.y = y
```

当子类的属性不存在时, 会引用父类的属性. 但当子类的属性存在时, 此属性就和父类同名的属性没有任何关系了.
```
class P:
    z="hello"

class C(P):
    pass

c=C()
print(c.z)		#hello
print(C.z)		#hello
print(P.z)		#hello

C.z="world"
print(c.z)		#world
print(C.z)		#world
print(P.z)		#hello
```

### 私有成员
以 `__`开头的变量为私有变量. 私有变量不能通过实例名直接访问. 

### 使用@property装饰器
@property和@methodName.setter注解可以让类方法像属性一样被直接使用

```python
class Temperature:
    def __init__(self):
        self._temp_fahr = 0

    @property
    def temp(self):
        return (self._temp_fahr - 32) * 5/9

    @temp.setter
    def temp(self, new_temp):
        self._temp_fahr = new_temp * 9/5 + 32

t = Temperature()
print(t._temp_fahr)
print(t.temp)

t.temp = 34
print(t._temp_fahr)
print(t.temp)
```

### 多重继承
python中多重继承分为新式类和经典类.python2.2版本前为经典类(类不需要继承object).后退出了新式类的概念(类需要继承object),即mro.目前只有在python2.2~2.7版本中既支持经典类,又支持新式类.
- 经典类遍历流程为从左到右, 深度优先. 存在的问题是会绕过子类方法的覆盖. 

	```python
    class A():
	    def foo1(self):
	        print "A"

	class B(A):
	    def foo2(self):
	        pass

	class C(A):
	    def foo1(self):
	        print "C"

	class D(B, C):
	    pass
		
	d = D()
	d.foo1() #输出是A,而不是C
	```

- 新式类采用mro C3算法.注意此算法不同于广度优先算法(核心是从左到右, 先深度优先, 遇到共同基类时才进行广度).

	```python
	class A(object):pass
	class B(A):pass
	class C(B):pass
	class D(A):pass
	class E(D):pass
	class F(C, E):pass
	```

	上述, 按广度优先,上述F对象遍历流程为[F,C,E,B,D,A]; 按mro C3算法, 上述F对象遍历流程为[F,C,B,E,D,A]