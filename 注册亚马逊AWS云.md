1.1 浏览器输入[https://aws.amazon.com/free](https://aws.amazon.com/free)

![image.png](https://upload-images.jianshu.io/upload_images/9902136-65bb89826de60215.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
> 注册过程需要绑定信用卡，我用的是visa卡绑定的,只有一年免费的，所以一年后记得删掉所有实例，解绑信用卡，关闭掉AWS账户。

本妹子薅羊毛不亦乐乎> < ![image](http://upload-images.jianshu.io/upload_images/9902136-b31760c6051b6c05.gif?imageMogr2/auto-orient/strip)


1.2 注册后登录，选择services->EC2

![image.png](https://upload-images.jianshu.io/upload_images/9902136-79cd7d94a812260a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
> Amazon EC2全称Amazon Elastic Compute Cloud，亚马逊弹性云服务器，是一个虚拟机，用户将可以在这个虚拟机上运行任何自己想要的软件或应用程序。

1.3 生成实例

![image.png](https://upload-images.jianshu.io/upload_images/9902136-c71d1e701c0d3f29.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

1.4 在亚马逊镜像库中搜索你最熟悉的系统
    我习惯用的是`centos7`，所以我选择了它。
    
![image.png](https://upload-images.jianshu.io/upload_images/9902136-d710f9fa6a8f0929.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

1.5 选择免费类型，其他选择按照默认就好

![image.png](https://upload-images.jianshu.io/upload_images/9902136-bef2a50a92f98fbe.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

1.6 生成添加秘钥，并将秘钥下载到本地

![image.png](https://upload-images.jianshu.io/upload_images/9902136-f0500859154ab7d5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

1.7 生成实例成功

![image.png](https://upload-images.jianshu.io/upload_images/9902136-2829ace8133f7c92.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

1.8 添加安全组，更改成添加的安全组

![image.png](https://upload-images.jianshu.io/upload_images/9902136-4bd8186004415228.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
> 如上配置是所以端口都能被访问，如果想要做限制的话，可以选择特殊的`IP`和端口
