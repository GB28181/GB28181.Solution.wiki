作者 ：[Eric](https://github.com/linyihong-git)   |  编辑: [Edward](https://github.com/crazybber)

本文的其他链接：[CSDN：(GB28181.Solution)+流媒体测试教程](https://blog.csdn.net/qq_16005627/article/details/105714572)
 | [WinTool视频播放测试指南](https://gitee.com/openstd/GB28181.Solution/wikis/pages?sort_id=2158306&doc_id=654761)

## 一、实现简单准备(本文基于Window调试,以后可以部署到linux)

1、下载(git clone)本项目https://github.com/GB28181/GB28181.Solution（develop分支)

2、流媒体测试服务器centos系统

3、支持gb28181的海康云台摄像机

4、搭建好流媒体服务器，可选用(srs/ZLMediaKit)，这里以srs为例，在centos服务器下载srs4.0,github地址： https://github.com/winlinvip/srs  （目前仅适用develop分支)

5、下载sip抓包工具 wireshark  下载地址：https://www.wireshark.org/#download
(附带wireshark使用过程中可能会发生的内存占用大，卡机的解决办法 https://blog.csdn.net/qq_16005627/article/details/105603395)


## 二、实现步骤 

通过GB28181.Solution配置好srs的服务器地址和端口，项目的wintool运行起来，点直播放视频，在srs服务器上可以看到rtp流已经推上来，可以实现rmtp、webrtc（低延时实测2秒内）、flv、hls(m3u8)输出

然后通过vlc进行播放

1、打开GB28181.WinTool项目，配置 Config/gb28181.xml
    主要配置好以下几个
   <LocalID>34020000002000000001</LoclID>SIP服务器ID 34020000002000000001

<LocalIP>127.0.0.1</LocalIP>本机IP 127.0.0.1 （或我本机IP192.168.197.108)

<LocalPort>5061</LocalPort>本机服务端口 5061

 <RemotePort>5060</RemotePort>设备端口

<MediaIP>47.115.1.118</MediaIP>流媒体服务器地址(srs)

<MediaPort>9000</MediaPort>流媒体服务器端口(srs)



![输入图片说明](https://img-blog.csdnimg.cn/20200503122352402.png?x-oss-process=image/watermark,type_ZmFuZ3poZW5naGVpdGk,shadow_10,text_aHR0cHM6Ly9ibG9nLmNzZG4ubmV0L3FxXzE2MDA1NjI3,size_16,color_FFFFFF,t_70 "屏幕截图.png")



2、对应在摄像机的配置如下：

![输入图片说明](https://images.gitee.com/uploads/images/2020/0426/190850_0d198fee_1470486.png "屏幕截图.png")

3、在srs的github中查看srs的运行办法，运行srs，以下为我整理的简单易懂的指令

------------------------------------------

Step1:拉git代码,切换到开发分支

git clone https://gitee.com/winlinvip/srs.oschina.git srs &&

cd srs/trunk &&

git remote set-url origin https://github.com/ossrs/srs.git &&

git pull

Step2:切换到开发分支

git checkout develop &&

./configure --with-gb28181 &&

make clean && make

------------------------------------------------

以上srs安装完毕,修改两个配置

打开trunk/conf/push.gb28181.conf

auto_create_channel   on;//原来off改为on

 host       47.XX.XXX.118;//原来$CANDIDATE改为你的服务器ip

----------------------------------------------

运行

./objs/srs -c conf/push.gb28181.conf

4、然后启动项目GB28181.WinTool 

![配置文件](https://github.com/GB28181/images/blob/master/wiki/article-1/4-0.png.png?raw=true)

![输入图片说明](https://images.gitee.com/uploads/images/2020/0426/193530_c780b090_1470486.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2020/0426/193612_ca278ee7_1470486.png "屏幕截图.png")

![检查推流](https://raw.githubusercontent.com/GB28181/images/master/wiki/article-1/6.png "检查推流")

5、到这一步，推流成功了，我们打开srs的测试http://ossrs.net/players/srs_gb28181.html 接口界面 ，可以实现rmtp、webrtc（低延时实测1秒内）、flv、hls(m3u8)输出，输入srs服务器IP进行播放

![输入图片说明](https://images.gitee.com/uploads/images/2020/0427/095927_4225fe0a_1470486.png "屏幕截图.png")
![操作步骤](https://raw.githubusercontent.com/GB28181/images/master/wiki/article-1/8.png "操作步骤")

6、非常罕有的能做到毫秒级延迟国标gb28181公网视频传送案例

![输入图片说明](https://images.gitee.com/uploads/images/2020/0427/100102_b46dda0a_1470486.png "屏幕截图.png")
可以实现rmtp、webrtc（低延时实测2秒内）、flv、hls(m3u8)输出


上面有相关操作步骤，本文章在后续我还有很多内容需要再补充和细化更新的，更多了解可以通过https://github.com/GB28181/GB28181.Solution项目，介绍内容中的“微信”加入开源群


觉得好的同学，记得点个赞！
