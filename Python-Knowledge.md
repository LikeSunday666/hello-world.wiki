```python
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
print(list[4]) #打印list中第四个元素及新增元素 #>> e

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

    
```