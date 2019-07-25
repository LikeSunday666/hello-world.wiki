```python
csv模块：comma separated values，简易版的excel
import csv
1. 初览csv：
for i in dir(csv):
    print(i) #用dir()函数看看它里面有什么东西
csv_file=open('articles.csv','w',newline='',encoding='utf-8')
writer = csv.writer(csv_file)
csv_file.close() #>> 最普通的写入方法，需要打开文件并关闭
2. 文件读取：
with open ('文件名.csv', newline = '', encoding = 'utf-8') as file:
    content = csv.reader(file)
    for row in content:
        print(row)
3. 文件写入：
with open ('文件名.csv'，'w(直接覆盖）/a(额外添加)', newline = '') as file:
    writer = csv.writer(file)
    writer.writerow([1,2,3,4])



```