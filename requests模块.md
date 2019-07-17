```python
import requests  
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
response.content #将Response对象的内容以二进制数据的形式返回,适用于图片、音频、视频的下载
response.text #把Response对象的内容以字符串的形式返回，适用于文字、网页源代码的下载
response.encoding = 'utf-8' #首先，目标数据本身是什么编码是未知的。用requests.get()发送请求后，  
# 我们会取得一个Response对象，其中，requests库会对数据的编码类型做出自己的判断。但是！这个判断有可能准确，也可能不准确

json: 网页inspect > Network (记录浏览器的所有请求) > XHR (一种不借助刷新网页即可传输数据的对象) > json (XHR中一种有组织的存储大量内容的数据，可以和列表以及字典相互转化）
# 我们总是可以将json格式的数据，转换成正常的列表/字典，也可以将列表/字典，转换成json
# 使用方法：
import requests
r = requests.get('url...')
print(r.json())

```