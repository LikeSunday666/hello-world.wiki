```python
import request  
#引入requests库  
res = requests.get('https://localprod.pandateacher.com/python-manuscript/crawler-html/sanguo.md')   
#发送请求，并把响应结果赋值在变量res上  
print(type(res))
#显示为request.models.Response,res是一个Response对象
#Response对象的四个常用属性：
![](https://res.pandateacher.com/crawler-l0-17-1-2019110.png)
```