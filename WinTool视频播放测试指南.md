作者 ：[Eric](https://github.com/linyihong-git)   |  编辑: [Edward](https://github.com/crazybber)

本文的其他链接：[CSDN：(GB28181.Solution)+流媒体测试教程](https://blog.csdn.net/qq_16005627/article/details/105714572)
 | [WinTool视频播放测试指南](https://gitee.com/openstd/GB28181.Solution/wikis/pages?sort_id=2158306&doc_id=654761)

## 一、实现简单准备

1、下载(git clone)本项目https://github.com/GB28181/GB28181.Solution（develop分支)

2、流媒体测试服务器centos系统

3、支持gb28181的海康云台摄像机

4、搭建好流媒体服务器，可选用(srs/ZLMediaKit)，这里以srs为例，在centos服务器下载srs4.0,github地址： https://github.com/winlinvip/srs  （目前仅适用develop分支)

5、下载sip抓包工具 wireshark  下载地址：https://www.wireshark.org/#download
(附带wireshark使用过程中可能会发生的内存占用大，卡机的解决办法 https://blog.csdn.net/qq_16005627/article/details/105603395)


## 二、实现步骤 

1、打开GB28181.WinTool项目，配置 Config/gb28181.xml
    主要配置好以下几个
   <LocalID>34020000002000000001</LocalID>  SIP服务器ID
   <LocalIP>127.0.0.1</LocalIP> 本机IP
   <LocalPort>5061</LocalPort>  本机服务端口


![配置](https://raw.githubusercontent.com/GB28181/images/master/wiki/article-1/1.png "配置")

![修改端口](https://raw.githubusercontent.com/GB28181/images/master/wiki/article-1/2.png "修改端口")



对应在摄像机的配置如下：

![输入图片说明](https://images.gitee.com/uploads/images/2020/0426/190850_0d198fee_1470486.png "屏幕截图.png")

然后启动项目GB28181.WinTool
![输入图片说明](https://images.gitee.com/uploads/images/2020/0426/193530_c780b090_1470486.png "屏幕截图.png")


![输入图片说明](https://images.gitee.com/uploads/images/2020/0426/193612_ca278ee7_1470486.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2020/0426/194236_e90add24_1470486.png "屏幕截图.png")

到这一步，推流成功了，我们打开srs的测试接口界面
![输入图片说明](https://images.gitee.com/uploads/images/2020/0427/095927_4225fe0a_1470486.png "屏幕截图.png")
![操作步骤](https://raw.githubusercontent.com/GB28181/images/master/wiki/article-1/8.png "操作步骤")
![输入图片说明](https://images.gitee.com/uploads/images/2020/0427/100102_b46dda0a_1470486.png "屏幕截图.png")
可以实现rmtp、webrtc（低延时实测2秒内）、flv、hls(m3u8)输出

http://ossrs.net/players/srs_gb28181.html
输入srs服务器IP进行播放

