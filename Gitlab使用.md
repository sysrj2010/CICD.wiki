一、汉化

Gitlab中文社区版地址：https://gitlab.com/xhang/gitlab

1、克隆版本库

cd /usr/local/src/
git clone https://gitlab.com/xhang/gitlab.git
 

2、获取当前Gitlab版本

gitlab_version=$(cat /opt/gitlab/embedded/service/gitlab-rails/VERSION)
 

3、比较汉化标签和原标签，导出patch用的diff文件

cd /usr/local/src/gitlab
git diff v${gitlab_version} v${gitlab_version}-zh > ../${gitlab_version}-zh.diff
 

4、先停止gitlab

gitlab-ctl stop
 

5、导入汉化补丁

patch -d /opt/gitlab/embedded/service/gitlab-rails -p1 < ../11.0.0-zh.diff
 

PS：如果出现类似以下内容，则按住回车，一直跳过就行了

复制代码
can't find file to patch at input line 5
Perhaps you used the wrong -p or --strip option?
The text leading up to this was:
--------------------------
|diff --git a/app/assets/javascripts/awards_handler.js b/app/assets/javascripts/awards_handler.js
|index eb0f06e..73e4833 100644
|--- a/app/assets/javascripts/awards_handler.js
|+++ b/app/assets/javascripts/awards_handler.js
--------------------------

6、然后启动gitlab


二、登录：

    1、地址：192.168.92.139  默认为80端口
    
    2、账号：root/访问时填写密码