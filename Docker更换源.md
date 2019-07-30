因为国外源在国内不友好，帮更换为ali源；

一、登录阿里

1、打开页面：https://cr.console.aliyun.com/cn-shanghai/instances/mirrors；

2、左下方菜单选择 【镜像加速器】，并复制打开页面的加速地址；

二、修改docker阿里源

修改或新增 /etc/docker/daemon.json

# vi /etc/docker/daemon.json

{

"registry-mirrors": ["http://hub-mirror.c.163.com"]

}