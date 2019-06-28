```python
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
list.append('e') #新元素添加至list末尾
del list[0] #删除list第零个元素
print(list[4]) #打印list中第四个元素及新增元素 #>> e
list.extend(list2) #合并两个list
list.sort()/list.sort(reverse=True) #列表排序：从小到大/从大到小
sum(list) #求list中所有值的和

#dictionary
dict = ['a':[1,2,3],'b':1000,'c':'d'] #字典和列表的嵌套
a = dict['a'] #>> a = [1,2,3]
b = a[0] #>> b = 1
print(dict['a'][0]) #>> 1
dict['c']='e' #改变字典中的值
dict['d']=1234 #>> 新增key与value，并在字典的最前面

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
参数：根据函数功能，括号里可以有多个参数，也可以不带参数，命名规则与函数名相同，默认参数必须在位置参数之后，但可以改变,*:不定长参数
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
random.randin(10,50) #10-50中随机选数
```