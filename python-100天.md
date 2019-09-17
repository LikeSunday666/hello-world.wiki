1st day:  
windows terminal: home+R, cmd, pip install-   
安装Jupyter工具并运行名为notebook的程序在浏览器窗口中进行交互式代码编写操作  
(可在windows termianl输入 jupyter noteboook运行，control c停止,也可在vs code中terminal完成此用法)

2nd day:
int()：将一个数值或字符串转换成整数，可以指定进制。  
float()：将一个字符串转换成浮点数。  
str()：将指定的对象转换成字符串形式，可以指定编码。  
chr()：将整数转换成该编码对应的字符串（一个字符）。  
ord()：将字符串（一个字符）转换成对应的编码（整数）。  

3rd day:
顺序结构和分支结构：需要判断后进行分支，在Python中，要构造分支结构可以使用if、elif和else关键字。所谓关键字就是有特殊含义的单词，像if和else

4th day: for ... in .. & while loop
range(101)可以产生一个0到100的整数序列。
range(1, 100)可以产生一个1到99的整数序列。
range(1, 100, 2)可以产生一个1到99的奇数序列，其中的2是步长，即数值序列的增量。

7th day:
str1 = 'hello, world!'
print(str1.capitalize())  # Hello, world!
print(str1.upper())  # HELLO, WORLD!
从字符串中查找子串所在位置
print(str1.find('or'))  # 8
print(str1.find('shit'))  # -1
print(str1.startswith('He'))  # False
print(str1.startswith('hel'))  # True
检查字符串是否以指定的字符串结尾
print(str1.endswith('!'))  # True
将字符串以指定的宽度靠右放置左侧填充指定的字符
print(str1.rjust(50, ' '))

str2 = '123asd'
检查字符串是否由数字构成
print(str2.isdigit())  # False
检查字符串是否以字母构成
print(str2.isalpha())  # False
检查字符串是否以数字和字母构成
print(str2.isalnum())  # True

str3 = '     aaaaaaa   '
获得字符串修剪左右两侧空格的拷贝
print(str3.strip()) #aaa


list2 = ['hello'] * 5
print(list2) #['hello', 'hello', 'hello', 'hello', 'hello']
list1.insert(1, 400) #在第一位插入400

可以通过完整切片操作来复制列表
fruits3 = fruits[:]
可以通过反向切片操作来获得倒转后的列表的拷贝
fruits5 = fruits[::-1]
首字母大写
fruit.title()

list1 = ['orange', 'apple', 'zoo', 'internationalization', 'blueberry']
list2 = sorted(list1)
sorted函数返回列表排序后的拷贝不会修改传入的列表
函数的设计就应该像sorted函数一样尽可能不产生副作用
list3 = sorted(list1, reverse=True)
通过key关键字参数指定根据字符串长度进行排序而不是默认的字母表顺序
list4 = sorted(list1, key=len)
给列表对象发出排序消息直接在列表对象上进行排序
list1.sort(reverse=True)

使用列表的生成式语法来创建列表:
f = [x for x in range(1, 10)]
    print(f)
    f = [x + y for x in 'ABC' for y in '123']
    print(f)
    # 用列表的生成表达式语法创建列表容器
    # 用这种语法创建列表之后元素已经准备就绪所以需要耗费较多的内存空间
    f = [x ** 2 for x in range(1, 50)]
    print(sys.getsizeof(f))  # 查看对象占用内存的字节数
    print(f)
    # 请注意下面的代码创建的不是一个列表而是一个生成器对象
    # 通过生成器可以获取到数据但它不占用额外的空间存储数据
    # 每次需要数据的时候就通过内部的运算得到数据(需要花费额外的时间)
    f = (x ** 2 for x in range(1, 10))
    print(sys.getsizeof(f))  # 相比生成式生成器不占用存储数据的空间
    print(f)
    for val in f:
        print(val,end = ',')
Python中还有另外一种定义生成器的方式，就是通过yield关键字将一个普通函数改造成生成器函数:
def fib(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
        yield a
值得注意的是，生成器函数本身不能打印其中的值，必须遍历才能输出其中的值

Python 的元组与列表类似，不同之处在于元组的元素不能修改，在前面的代码中我们已经不止一次使用过元组了。顾名思义，我们把多个元素  
组合到一起就形成了一个元组，所以它和列表一样可以保存多条数据。

Python中的集合跟数学上的集合是一致的，不允许有重复元素，而且可以进行交集、并集、差集等运算。

8th day:
类的创建：
```python
class student(object):
# __init__是一个特殊方法用于在创建对象时进行初始化操作
# 通过这个方法我们可以为学生对象绑定name和age两个属性
    def __initial__(self,name,age):
        self.name = name
        self.age = age
#方法：学习
    def study(self,course_name):
        print('%s正在学习%s'%(self.name,course_name)
#方法：看电影
    def watch_movie(self):
        if self.age <18:
            print('观看熊出没')
        else:
            print('观看岛国电影')
```
9th day: 
面向对象编程进阶，当类的属性不公开时可用_+name来表示该属性受保护，如果需要  
访问可使用@property包装器来包装getter和setter方法：此时直接调用._properties不可取
只能调用@property下的method来return该property的值，同理要修改该propert的值时，也
需要调用@property.setter下的method来修改
```python
class Person(object):
    def __init__(self, name, age):
        self._name = name
        self._age = age
    # 访问器 - getter方法
    @property
    def name(self):
        return self._name
    # 访问器 - getter方法
    @property
    def age(self):
        return self._age
    # 修改器 - setter方法
    @age.setter
    def age(self, age):
        self._age = age

__slots__限定类的属性
# 限定Person对象只能绑定_name, _age和_gender属性
__slots__ = ('_name', '_age', '_gender')
只对当前类的对象生效，对子类并不起任何作用。
```