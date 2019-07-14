![](https://res.pandateacher.com/d2g%2001-2019325115528.png)
BeautifulSoup库以来解析数据及提取数据，读懂html文件并且从中提取需要的数据
```python
bs对象 = BeautifulSoup(要解析的文本[must be string],'解析器'[例如html.parser,python内置])
# 解析数据：
from bs4 import BeautifulSoup
...
html = res.text # html返回string类的值
soup = BeautifulSoup(html,'html.parser')
# soup的数据类型是<class 'bs4.BeautifulSoup'>，说明soup是一个BeautifulSoup对象
# 尽管显示出soup与html的形式一样，但是其内核不相同，html为string类，而soup是BeautifulSoup对象，如果直接打印会以str方式显示，  
但是他作为BeautifulSoup对象，之后可以使用BeautifulSoup对象内部的属性和方法来进行对内容的调用，至此解析数据完成。

# 提取数据：
find()与find_all()：
# find()与find_all()是BeautifulSoup对象的两个方法，它们可以匹配html的标签和属性，把BeautifulSoup对象里符合要求的数据都提取出来。  
它俩的用法基本是一样的，区别在于，find()只提取首个满足要求的数据，而find_all()提取出的是所有满足要求的数据
```
![](https://res.pandateacher.com/2019-01-23-16-36-57.png)
```python
Tag对象
```