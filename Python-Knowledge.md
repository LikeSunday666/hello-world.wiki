```python
#运算符号
%:余数运算，5%4=1,10%4=2

#print
print('') #换行
print('asd', end='!') #不换行并加入感叹号,end默认换行
print('asd', sep='+') #sep控制多个值之间的分隔符，默认是空格

#list
list = ['a','b','c','d'] #列表赋值
print(list) #打印表格 #>> ['a','b','c','d'] 
print(len(list)) #打印列表长度 #>> 4
print(type(list)) #打印列表类型 #>> <class 'list'>
print(list[3]) #打印list中第三个元素 #>> d
print(list[-2]) #打印list中倒数第二个元素 #>> c
print(list[0:4]) #打印list中0,1,2,3的元素 #>> ['a','b','c','d']
print(list[1:3]) #打印list中1,2的元素 #>> ['b','c']
print(list[1:]) #打印list中第一个及之后的元素 #>> ['b','c','d']
print(list[:2]) #打印list中第二个以前的元素 #>> ['a','b']
list.append('e') #新元素添加至list末尾,且一次只能添加一个
del list[0] #删除list第零个元素
print(list[4]) #打印list中第四个元素及新增元素 #>> e
list.extend(list2) #合并两个list
list.sort()/list.sort(reverse=True) #列表排序：从小到大/从大到小
sum(list) #求list中所有值的和
num = [0,1,0,1,2]
print(num.index(1))  # 数字1首先出现的索引位置是list[1]（索引位置从0开始）。
print(num.index(2))  # 数字2首先出现的索引位置是list[4]。
print(num[-1]) #>> 2

#dictionary
dict = ['a':[1,2,3],'b':1000,'c':'d'] #字典和列表的嵌套
a = dict['a'] #>> a = [1,2,3]
b = a[0] #>> b = 1
print(dict['a'][0]) #>> 1
dict['c']='e' #改变字典中的值
dict['d']=1234 #>> 新增key与value，并在字典的最前面
dict.items() #>> key，value pair成为一个list

#for
for i in dict: 
    dict[i][0] = abc #i依次读取=遍历dict中的key并且替换value中的第零个
一般使用在次数已知的loop情况，for i in range[3], 0,1,2共三次
for i in [1,2,3]: #遍历列表
for range(3): #遍历range()函数

#while
使用在次数未知的loop情况

#库
import numpy as np #导入 numpy库，下面出现的 np 即 numpy库 

#函数（function）
函数名：1. 名字最好能体现函数的功能，一般用小写字母和单下划线、数字等组合
       2. 不可与内置函数重名（内置函数不需要定义即可直接使用）
def math(x):
参数：根据函数功能，括号里可以有多个参数，也可以不带参数，命名规则与函数名相同，默认参数必须在位置参数之后，但可以改变
不定长参数: 参数以一个*号开头的代表着一个任意长度的元组(tuple)，可以接收连续一串参数，如1，2，3
参数以两个*号开头的代表着一个字典，参数的形式是“key=value”，接受连续任意多个参数。
规范：括号是英文括号，后面的冒号不能丢
    y = 3x + 5
函数体：函数的执行过程，体现函数功能的语句，要缩进，一般是四个空格
    return y
return语句：后面可以接多种数据类型，如果函数不需要返回值的话，可以省略，要是返回多个值只需直接写在return后面并用逗号隔开

#x ** y 表示 x的y次幂

#tuple元组
区别于list，tuple中元素不可变更

#random
引入随机模块
random.choice()
random.randint(10,50) #10-50中随机选整数

#格式化字符
%f,%d,%s分别代表float，integer和string
print('asd%f,asd%d,asd%s'%(i,j,k)) #i,j,k分别为float，integer和string被代入所打印的字符串中,格式为：'%d %d' % (1, 2),%.1f表示保留一位小数
print('asd{},asd{}'.format(a,b)) #a,b按顺序带入大括号中和字符串一块被打印出来，格式为：'string'.format(),且可以改变顺序：'string{1},string{0}'.format(a,b)'这时a与b的顺序根据调用而改变

#python的取整函数：向上取整，向下取整，四舍五入取整
import math #输入math模块
math.ceil(2.3,2.6) #>> 都是3，向上取整 
math.floor(2.3,2.6) #>> 都是2，向下取整 int()也可以向下取整
round(2.3,2.6) #>> 2,3，四舍五入取整

#多行注释：
多行注释有两种快捷操作：1、在需要注释的多行代码块前后加一组三引号''' 2、选中代码后使用快捷键操作：Windows快捷键是ctrl+/，Mac为cmd+/，适用于本地编辑器）

#try…except…
try: #尝试以下代码，需缩进
except ***（ValueError）: 
# 方法1：除非报错***（ValueError）则运行以下代码，需缩进
# 方式2：将两个（或多个）异常放在一起，只要触发其中一个，就执行所包含的代码。
# except(ZeroDivisionError,ValueError):
#     print('你的输入有误，请重新输入！') 
# 方式3：常规错误的基类，假设不想提供很精细的提示，可以用这个语句响应常规错误。
# except Exception:
#     print('你的输入有误，请重新输入！')

#类的创建及初始化:
class Capital:
     name = 'james'
     def say(self):     
         print(self.name + '是中国人')
 person = Chinese()
 person.say() #>> james是中国人
初始化方法：定义初始化方法的格式是def __init__(self)，是由init加左右两边的【双】下划线组成（ initialize “初始化”的缩写）。初始化方法的作用在于：当每个实例对象创建时，该方法内的代码无须调用就会自动运行。

类的继承：class A(B): #A is subclass and B is superclass,所有实例都属于根类object，多层继承：子类创建的实例可调用所有层级父类的属性和方法。多重继承：一个类，可以同时继承多个类，语法为class A(B,C,D):。假设我们将“出生在江苏，定居在广东的人”设为一个类Yuesu，那么，它的创建语句则为class Yuesu(Yue,Su)括号里Yue和Su的顺序是有讲究的。和子类更相关的父类会放在更左侧。我认为“出生在江苏，定居在广东的人”在穿着和饮食等方面会更接近广东人，所以将 Yue 放在 Su 的左侧。所以，广东人创建的实例在调用属性和方法时，会先在左侧的父类中找，找不到才会去右侧的父类找。（可理解为“就近原则”）

#__str__(self):只要在类中定义了__str__(self)方法，那么当使用print打印实例对象的时候，就会直接打印出在这个方法中return的数据
book1 = Book(...)
print(book1) # 直接打印对象即可，不能写成print(book1.__str__())

#pass: 表示'跳过'，不执行其他操作
#函数isinstance()，可以用来判断某个实例是否属于某个类
```