![发用一封邮件的代码](https://res.pandateacher.com/2019-02-18-17-48-46-2019218174847.png)

'''python
1. smtplib是一个模块，其中SMTP是一个类，所以调用其中方法时：smtplib.SMTP.XXXX,为了减少代码冗余，直接创造实例，a=smtplib.SMTP(),之后调用方法可以直接 a.XXXX()
例：server = smtplib.SMTP()
server.connect(host, port)
server.login(username, password) 
server.sendmail(from_addr, to_addr, msg.as_string()) 
server.quit()
2. host为服务器域名，可搜索到，port为端口，默认为25，可搜索到（一般都在POP&IMAP设置中）
3. username为登录的邮箱地址，password为授权码而非邮箱密码（须通过SMTP设置即密保授权获得）
4. from_addr:为邮件发送地址=username，to_addr：为邮件收件人地址，msg为邮件内容，字符串类型
'''