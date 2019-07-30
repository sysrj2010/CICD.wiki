一、实验环境：

1、VM虚拟机环境；

2、CentOS7.6系统；

二、修改CentOS

1、升级CentOS7.6内核至5.1版本
（[CentOS升级内核](https://github.com/sysrj2010/CICD/wiki/CentOS7.6%E5%8D%87%E7%BA%A7%E5%86%85%E6%A0%B8%EF%BC%88%E7%BD%91%E6%96%87%E6%94%B6%E9%9B%86%EF%BC%89)）


2、修改测试机静态IP地址：vi /etc/sysconfig/network-scripts/ifcfg-ens33(网卡配置文件)

--------------------------

BOOTPROTO="static"

IPADDR=192.168.92.139

NETMASK=255.255.255.0

GATEWAY=192.168.92.2

DNS1=114.114.114.114

--------------------------

3、修改测试机hostname: vi /etc/hostname

三、安装Docker

1、安装需要的软件包， yum-util 提供yum-config-manager功能，另外两个是devicemapper驱动依赖的
$ sudo yum install -y yum-utils device-mapper-persistent-data lvm2

2、设置yum源
$ sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

3、可以查看所有仓库中所有docker版本，并选择特定版本安装
$ yum list docker-ce --showduplicates | sort -r

4、安装docker
$ sudo yum install docker-ce

5、启动并加入开机启动
$ sudo systemctl start docker
$ sudo systemctl enable docker

6、验证安装是否成功
$ docker version