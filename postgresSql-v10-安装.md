#下载安装包postgresql-10.10-1-linux-x64.run

#增加执行权限 
chmod +x postgresql-10.10-1-linux-x64.run

#安装
./postgresql-10.10-1-linux-x64.run

#增加用户
groupadd db
useradd -g db postgres

#增加数据目录
mkdir pg/data
chown postgres pg/data

#增加日志目录
mkdir pg/logs
chown postgres pg/logs

#切换用户，执行数据初始化
bin/initdb -D pg/data/

#启动数据库
bin/pg_ctl -D pg/data -l logs/pg start
