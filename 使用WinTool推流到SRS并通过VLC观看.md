### 将直播流推到SRS服务器并利用VLC观看

作者： 夜色   |  编辑: [Edward](https://github.com/crazybber)


1.安装srs

git clone https://gitee.com/winlinvip/srs.oschina.git srs 

cd srs/trunk  

git remote set-url origin https://github.com/ossrs/srs.git 

git checkout 4.0release

git pull

./configure --with-gb28181 && make clean && make

2.修改配置文件

vi conf/push.gb28181.conf

2.1 将host $CANDIDATE 改为 SRS 主机IP

2.2 将auto_create_channel off;改为auto_create_channel on;

2.3 保存文件退出

![修改配置文件](https://github.com/GB28181/images/blob/master/wiki/article-2/article-21.png "修改配置文件")

3.启动SRS

./objs/srs -c conf/push.gb28181.conf 

![启动SRS](https://github.com/GB28181/images/blob/master/wiki/article-2/article-22.png)

成功画面

4.修改直播地址

在gb28181.solution的wintool工程中找到以下代码，并修改IP和端口

![并修改IP和端口](https://github.com/GB28181/images/blob/master/wiki/article-2/article-23.png)

启动后，等待终端连上，然后查询目录，选中设备然后直播

![查询目录，选中设备然后直播](https://github.com/GB28181/images/blob/master/wiki/article-2/article-24.png)

此时SRS端可以看到日志

![看到日志](https://github.com/GB28181/images/blob/master/wiki/article-2/article-25.png)

5.观看

在VLC中输入rtmp://SRS的IP:1935/live/chid1432778632 就可以看到监控画面了

![观看](https://github.com/GB28181/images/blob/master/wiki/article-2/article-26.png)

摄像头的设置图

![摄像头的设置图](https://github.com/GB28181/images/blob/master/wiki/article-2/article-27.png)

![摄像头的设置图](https://github.com/GB28181/images/blob/master/wiki/article-2/article-28.png)
