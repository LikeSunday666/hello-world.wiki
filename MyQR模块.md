Terminal制造gif二维码：
D:\python\Scripts>myqr JintianWang -v 2 -l L -n test.gif -d D:\python\Scripts -p testgif.gif -c -con 1.5 -bri 1.6
1.路径为python\Scripts
2.myqr 开头+直接想要被扫描的内容（JintianWang，也可以是URL）
3.-v：version(1-40),-l：level (L,M,Q,H),-n：保存的名字及格式，-d：保存路径, -p：可以与二维码结合的图片或者动图，-c：彩色 -con：对比度（默认为1） -bri：亮度（默认为1）
4. 生成成功

Import方法：
```python
from MyQR import myqr
version, level, qr_name = myqr.run(
	words='Jintian',
    version=1,
    level='H',
    picture='testgif.gif',
    colorized=True,
    contrast=1.0,
    brightness=1.0,
    save_name='test.gif',
    save_dir=r'C:\Users\wangj\Desktop\test',
	)
``` 