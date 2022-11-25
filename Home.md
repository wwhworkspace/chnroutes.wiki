Welcome to the chnroutes wiki!

执行一下命令会报错：
python chnroutes.py -p win

报错信息：
urllib2.URLError: <urlopen error [Errno 8] _ssl.c:499: EOF occurred in violation of protocol>

原因：不支持https

解决：
将https://ftp.apnic.net/apnic/stats/apnic/delegated-apnic-latest
更换成：
http://ftp.apnic.net/apnic/stats/apnic/delegated-apnic-latest



![image](https://user-images.githubusercontent.com/9362922/204008695-7bc55e13-59b5-4e5b-8e04-a2bda7f8295f.png)
