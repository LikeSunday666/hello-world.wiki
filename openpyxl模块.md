excel小知识: 
1.工作簿(workbook)：单个excel文档
2.工作边(worksheet)：每个工作簿里可以有多个工作表，打开的那个叫做活动表
3.单元格(cell)：行列相交的方格如A1

```python
excel 写入：
import openpyxl #引入openpyxl
wb = openpycl.Workbook() #利用openpyxl.Workbook()函数创建新的workbook（工作薄）对象，就是创建新的空的Excel文件。
sheet = wb.active #wb.active就是获取这个工作薄的活动表，通常就是第一个工作表。
sheet.title = 'new title' #可以用.title给工作表重命名。现在第一个工作表的名称就会由原来默认的“sheet1”改为"new title"。
sheet['A1'] = '漫威宇宙' #把'漫威宇宙'赋值给第一个工作表的A1单元格，就是往A1的单元格中写入了'漫威宇宙'
row = ['美国队长','钢铁侠','蜘蛛侠'] #把我们想写入的一行内容写成列表，赋值给row。
sheet.append(row) #用sheet.append()就能往表格里添加这一行文字。
wb.save('Marvel.xlsx') #保存新建的Excel文件，并命名为“Marvel.xlsx”

excel 读取：
wb = openpyxl.load_workbook('Marvel.xlsx') #利用openpyxl.load_workbook()函数来加载现有的workbook
sheet = wb['new title'] #获取名字为new title的worksheet
sheetname = wb.sheetnames' #将wb中sheet的名字存下来
A1_cell = sheet['A1'] #找出sheet中的A1格子
A1_value = A1_cell.value #将A1中的值存在A1_value中

```