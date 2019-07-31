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
# json是一种特殊的字符串，这种字符串特殊在它的写法——它是用列表/字典的语法写成的 '[1,2,3,]'
# 我们总是可以将json格式的数据，转换成正常的列表/字典，也可以将列表/字典，转换成json
# 使用方法：
import requests
r = requests.get('url...')
print(r.json())

# 如何在XHR中找到想要爬取的信息：
```
![](https://res.pandateacher.com/crawler-l4-11-201919.png)

```python
# 如何带参数请求数据：
# 将Query String Parametres里的内容，直接复制下来，封装为一个字典，传递给params。只是有一点要特别注意：要给他们打引号，让它们变字符串,并且以逗号隔开
parameter = {'':''}
res = requests.get(url, params = parameter)
# 修改Requests Headers:如果我们想告知服务器，我们不是爬虫是一个正常的浏览器，就要去修改user-agent，只需封装一个字典
url = '....'
headers = {'user-agent':'my-app/0.0.1'} #使用header是默认的习惯
res = requests.get(url, headers = headers)

# 当涉及到登录是，需要有cookies（服务器发出的带有账号密码的信息并被存在本地中）,使用requests.post(), 和  
requests.get()的区别是，get中的参数会显示在url中，而我们不想显示我们的账号及密码，所以使用post，参数为data而不是params
# 提取cookies:
url1 = ''
header = {'':''}
data = { '':''}
login_in = requests.post(url1, headers = header, data = data) #>>发起登录请求
cookies = login_in.cookies # 从login_in对象中取得cookies
url2 = ''
header2 = {'':''}
data2 = {'':''}
comment = requests.post(url2, headers = header2, data = data2, cookies  = cookies)
#带有header，data(参数),以及cookies来post，发起评论请求
#登录的cookies其实包含了很多名称和值，真正能帮助我们发表评论的cookies，只是取了登录cookies中某一小段值而已。  
#所以登录的cookies和评论成功后，你在【wp-comments-post.php】里的headers面板中看到的cookies是不一致的。#

#sessions:会话为打开浏览器到关闭浏览器的过程，其中服务器用session负责记录用户会话的信息，cookies会包含session信息，使得  
用户登录后之前加入购物车的物品信息得以保留
import requests
session = requests.session()
session.post(url, headers = headers, data = data)
print(type(session.cookies)) #>> <class 'requests.cookes.RequestsCookieJar'>, session.cookies就是登陆的cookies
print(session.cookies) #>> cookies值有点像字典和列表
#如何保留登录状态，将包含登录信息的cookies存入本地txt：cookies转成字典，使用json模块转成字符串写入.txt
```
![](https://res.pandateacher.com/crawler-l8-20-2019111.png)
```python
import requests, json
session = requests.session()
session.post(url, headers = headers, data = data)
cookies_dict = requests.utils.dict_from_cookiejar(session.cookies)
cookies_str = json.dumps(cookies_dict)
with open('cookies.txt','w') as file:
    file.write(cookies_str)

#读取cookies，和存储cookies相反，现将.txt中的字符串使用json模块转成字典，然后转成cookies格式
cookies_txt = open('cookies.txt', 'r') 
cookies_dict = json.loads(cookies_txt.read())
cookies = requests.utils.cookiejar_from_dict(cookies_dict)
session.cookies = cookies
```