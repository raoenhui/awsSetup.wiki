服务端开启ss服务
```bash
#用ssh登录
ssh -i "a.pem" centos@ec2-3-16-129-69.us-east-2.compute.amazonaws.com
#切换root用户
sudo su

#开始真正安装啦
#用pip安装ss服务
yum install python-setuptools && easy_install pip
#安装小飞机
pip install shadowsocks
#启动ssserver
ssserver -p 443 -k MyPass -m rc4-md5 -d start
```
> ssserver命令中 443是指端口 MyPass是指密码 rc4-md5是指加密方式，这些小伙伴们都可以自定义修改

> 停止ss服务可用 ssserver -d stop