1、拉取镜像
docker pull jenkinsci/blueocean

2、创建数据卷
docker volume create jenkins_data

3、启动BlueOcean
docker run -p 8080:8080 -p 50000:50000 -v jenkins_data:/var/jenkins_home jenkinsci/blueocean

4、访问（启动时查看访问密码）
打开网页IP:8080，复制粘贴终端中的密钥，点击下一步，安装插件后创建用户，Jenkins环境即搭建完成。

