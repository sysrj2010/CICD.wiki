一、下载安装包postgresql-10.10-1-linux-x64.run

二、增加执行权限 
chmod +x postgresql-10.10-1-linux-x64.run

三、安装
./postgresql-10.10-1-linux-x64.run

四、增加用户
groupadd db
useradd -g db postgres

五、增加数据目录
mkdir pg/data
chown postgres pg/data

六、增加日志目录
mkdir pg/logs
chown postgres pg/logs

七、切换用户，执行数据初始化
bin/initdb -D pg/data/

八、启动数据库
bin/pg_ctl -D pg/data -l logs/pg start

如启动出错参考logs/pg的错误提示解决

九、开远程访问：

1、vi postgresql.conf    listen_addresses='*'

2、vi pg_hba.conf
    
host all all 127.0.0.1/32 md5行下添加以下配置

host    all    all    0.0.0.0/0    trust

