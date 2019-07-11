```python
import request  
#引入requests库  
res = requests.get('https://localprod.pandateacher.com/python-manuscript/crawler-html/sanguo.md')   
#发送请求，并把响应结果赋值在变量res上  
print(type(res))
#显示为request.models.Response,res是一个Response对象
#Response对象的四个常用属性：
```
![Response](https://res.pandateacher.com/crawler-l0-17-1-2019110.png)
```python
res.status_code #响应状态码，200表示服务器同意了请求并返回了数据
#常见响应状态码：
```
![](https://res.pandateacher.com/CLeWOrD_cLenfWDnvN64aUYuqaAwOrD_z3n5GnHwtJkMEULI.png)
```python
response.content #将Response对象的内容以二进制数据的形式返回
```