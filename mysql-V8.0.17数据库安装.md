##安装成功后手工整理

#下载mysql v8
https://cdn.mysql.com//Downloads/MySQL-8.0/mysql-8.0.17-el7-x86_64.tar.gz

#解压至/usr/local/mysql
tar xvf XXXX

#创建文件夹并赋访问权限 
chown mysql /usr/local/mysql

mkdir /usr/local/mysql/tmp_var

chown mysql /usr/local/mysql/tmp_var

mkdir /usr/local/mysql/log

chown mysql /usr/local/mysql/log

mkdir /usr/local/mysql/data

chown mysql /usr/local/mysql/data

#修改/etc/my.cnf

[mysqld]

symbolic-links=0

[mysqld]

port=3306

basedir=/usr/local/mysql

datadir=/usr/local/mysql/data

log-error=/usr/local/mysql/log/mysql.log

pid-file=/usr/local/mysql/tmp_var/mysql.pid

socket=/usr/local/mysql/tmp_var/mysql.socket

user=mysql

[mysqld_safe]

port=3306

basedir=/usr/local/mysql

datadir=/usr/local/mysql/data

log-error=/usr/local/mysql/log/mysql.log

pid-file=/usr/local/mysql/tmp_var/mysql.pid

socket=/usr/local/mysql/tmp_var/mysql.socket

user=mysql


#创建mysql组及用户
groupadd mysql

useradd -g mysql mysql

#初始化数据
mysqld --initialize

#启动数据库

添加mysql服务

命令：cp support-files/mysql.server /etc/init.d/mysql

启动mysql服务

命令：service mysql start

关闭mysql服务

命令：service mysql stop

添加开机启动服务

命令：chkconfig --add mysql

#查看/usr/local/mysql/log/mysql.log

v8中root密码是记录在这个文件中的，如果启动失败可以在这个文件中查看原因

#登录修改密码
mysql -h127.0.0.1 -uroot -p*****

ALTER USER USER() IDENTIFIED BY 'XXXXXXXX';


