```python
#运算符号
%:余数运算，5%4=1,10%4=2

#print
print('') #换行
print('asd', end='!') #不换行并加入感叹号,end默认换行
print('asd', sep='+') #sep控制多个值之间的分隔符，默认是空格
end ='\n' #默认换行 end = ''#参数为空则不换行
'\r' #回到到当前开头
ljust(width,fillchar(默认空格)) #当新一行的字符长度没有上一行的长时，需要用空格覆盖之前过长的字符串
用法：
import time
for i in range(10):
    time.sleep(0.4)
    print('\r',str('asd{}'.format(i)).ljust(2),end='')
#>> 同行倒计时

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
# 直接读取dic的值而不用先读键再读值
for value in DictName.values():
# value的名字可以自行另取
# DictName是要遍历的字典的名称
# .values():是固定的用法
# 同时读取dic的键与值
for k,v in DictName.items():
#遍历字典的键值对，k对应键，v对应值
#k,v 的名字可以自己取，DictName是字典名

#for
for i in dict: 
    dict[i][0] = abc #i依次读取=遍历dict中的key并且替换value中的第零个
一般使用在次数已知的loop情况，for i in range[3], 0,1,2共三次
for i in [1,2,3]: #遍历列表
for range(3): #遍历range()函数

#while
使用在次数未知的loop情况，使用break跳出循环，使用continue跳回循环开头并开始下一轮循环

#库
import numpy as np #导入 numpy库，下面出现的 np 即 numpy库 

#函数（function）
函数名：1. 名字最好能体现函数的功能，一般用小写字母和单下划线、数字等组合
       2. 不可与内置函数重名（内置函数不需要定义即可直接使用）
def math(x):
参数：根据函数功能，括号里可以有多个参数，也可以不带参数，命名规则与函数名相同，默认参数必须在位置参数之后，  
但可以改变
不定长参数: 参数以一个*号开头的代表着一个任意长度的元组(tuple)，可以接收连续一串参数，如1，2，3
参数以两个*号开头的代表着一个字典，参数的形式是“key=value”，接受连续任意多个参数。
规范：括号是英文括号，后面的冒号不能丢
    y = 3x + 5
函数体：函数的执行过程，体现函数功能的语句，要缩进，一般是四个空格
    return y
return语句：后面可以接多种数据类型，如果函数不需要返回值的话，可以省略，要是返回多个值只需直接写在return后面并用逗号隔开

#x ** y 表示 x的y次幂

#如果我们导入的模块除了定义函数之外还中有可以执行代码，那么Python解释器在导入这个模块时就会执行这些代码，  
事实上我们可能并不希望如此， 因此如果我们在模块中编写了执行代码，最好是将这些执行代码放入如下所示的条件中， 
这样的话除非直接运行该模块，if条件下的这些代码是不会执 行的，因为只有直接执行的模块的名字才是“__main__”。
# __name__是Python中一个隐含的变量它代表了模块的名字
# 只有被Python解释器直接执行的模块的名字才是__main__

#tuple元组
区别于list，tuple中元素不可变更

#random
引入随机模块
random.choice()
random.randint(10,50) #10-50中随机选整数

#格式化字符
%f,%d,%s分别代表float，integer和string
print('asd%f,asd%d,asd%s'%(i,j,k)) #i,j,k分别为float，integer和string被代入所打印的字符串中,格式为：'%d %d' % (1, 2),%.1f表示  
保留一位小数
print('asd{},asd{}'.format(a,b)) #a,b按顺序带入大括号中和字符串一块被打印出来，格式为：'string'.format(),且可以改变顺 
  序：'string{1},string{0}'.format(a,b)'这时a与b的顺序根据调用而改变

#python的取整函数：向上取整，向下取整，四舍五入取整
import math #输入math模块
math.ceil(2.3,2.6) #>> 都是3，向上取整 
math.floor(2.3,2.6) #>> 都是2，向下取整 int()也可以向下取整
round(2.3,2.6) #>> 2,3，四舍五入取整

#多行注释：
多行注释有两种快捷操作：1、在需要注释的多行代码块前后加一组三引号''' 2、选中代码后使用快捷键操作：Windows快捷键是ctrl+/，Mac为 
 cmd+/，适用于本地编辑器）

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
初始化方法：定义初始化方法的格式是def __init__(self)，是由init加左右两边的【双】下划线组成（ initialize “初始化”的缩写）。初始化方 
 法的作用在于：当每个实例对象创建时，该方法内的代码无须调用就会自动运行。

类的继承：class A(B): #A is subclass and B is superclass,所有实例都属于根类object，多层继承：子类创建的实例可调用所有层级父类的属 
 性和方法。多重继承：一个类，可以同时继承多个类，语法为class A(B,C,D):。假设我们将“出生在江苏，定居在广东的人”设为一个类Yuesu，那 
 么，它的创建语句则为class Yuesu(Yue,Su)括号里Yue和Su的顺序是有讲究的。和子类更相关的父类会放在更左侧。我认为“出生在江苏，定居在广东 
 的人”在穿着和饮食等方面会更接近广东人，所以将 Yue 放在 Su 的左侧。所以，广东人创建的实例在调用属性和方法时，会先在左侧的父类中找，找 
 不到才会去右侧的父类找。（可理解为“就近原则”）

#__str__(self):只要在类中定义了__str__(self)方法，那么当使用print打印实例对象的时候，就会直接打印出在这个方法中return的数据
book1 = Book(...)
print(book1) # 直接打印对象即可，不能写成print(book1.__str__())

#pass: 表示'跳过'，不执行其他操作
#函数isinstance()，可以用来判断某个实例是否属于某个类

#encode() 编码 & decode() 解码
'你想编码的内容'.encode('你使用的编码表')
(b)'你想解码的内容'.decode('你使用的编码表')
#所谓的编码，其实本质就是把str（字符串）类型的数据，利用不同的编码表，转换成bytes（字节）类型的数据。
```
![编码表](https://res.pandateacher.com/L-15-10-201911515453.png)

```python
#将人类语言编码后得到的结果，有一个相同之处，就是最前面都有一个字母b，比如b'\xce\xe2\xb7\xe3'，这代表它是bytes（字节）类型的数据。
print(type('啦啦')) #>> <class 'str'>
print(type(b'\xce\xe2\xb7\xe3') #>> <class 'bytes'>
#\x是分隔符，用来分隔一个字节和另一个字节。网址里面有好多的%，它们也是分隔符，替换了Python中的\x

#文件读写：
文件读取：开——读——关，Windows系统里，常用\来表示绝对路径，/来表示相对路径：open('C:\\Users\\Ted\\Desktop\\test\\abc.txt')   
#将'\'替换成'\\' open(r'C:\Users\Ted\Desktop\test\abc.txt') #在路径前加上字母r
open()函数里面有三个参数:file1 = open('/Users/Ted/Desktop/test/abc.txt','r',encoding='utf-8')
    1. 路径：'/Users/Ted/Desktop/test/abc.txt'
    2. 'r'：字符串 'r'，表示 read，表示我们以读的模式打开了这个文件，除了'r',其他还有'w'(写入)，'a'(追加)等模式。
    3. encoding='utf-8'：表示的是返回的数据采用何种编码，一般采用utf-8或者gbk
文件写入：开——写——关：file1 = open('/Users/Ted/Desktop/test/abc.txt', 'w',encoding='utf-8')，**'w'**写入模式会给你暴力清空掉文  
件，然后再给你写入。如果你只想增加东西，而不想完全覆盖掉原文件的话，就要使用**'a'**模式，表示append，你学过，它是追加的意思
two hints：1.write()函数写入文本文件的也是字符串类型。2.在'w'和'a'模式下，如果你打开的文件不存在，那么open()函数会自动帮你创建一个  
```
![](https://res.pandateacher.com/L-15-25-201911515955.png)

```python
# with用法：with open('abc.txt','a') as file1 #无需close()
# 按行读取：realines() #每一行数据会被存为list中的一个值，可以被遍历
# split()来把字符串分开，它会按空格把字符串里面的内容分开
# join():a=['c','a','t']
b=''
print(b.join(a)) #>> cat
c='-'
print(c.join(a)) #>> c-a-t

#模块：
1.import
2.from... import...:
from test import hi # 从模块test中导入函数“hi”
hi() #调用hi函数
from xx模块 import *,*代表所有


```