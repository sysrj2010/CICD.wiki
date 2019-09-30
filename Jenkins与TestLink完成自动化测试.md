一、TestLink中生成Developer Key：TestLink中"我的设置"生成新的密钥

二、Jenkins安装TestLink插件

三、Jenkins中：Jenkins > 系统管理>系统设置>Testlink

四、Jenkins构建中增加TestLink并按要求填写：

       TestLink Version：在步骤三中定义的名称

       Test Project Name：TestLink中创建的项目名称

       Test Plan Name	：TestLｉnk中创建的测试计划名称

       Build Name：build_$BUILD_NUMBER（固定）

       Custom Fields：TestLink 中定义的关键字

       Test Plan Custom Fields：TestLink 中定义的关键字

       Include Pattern：**/testng-results.xml

       Key Custom Field：TestLink 中定义的关键字

五、在TestLink创建关键字并应用到项目（同步骤四）

六、在TestLink中创建需求（可不创建）

七、创建测试用例，自动执行，填写好类路径，关联到需求（如有）

八、创建测试计划并把用例分配到计划

九、测试执行中创建执行版本

十、提供代码并触发自动构建。

目前存在的问题：用例关联java类正常执行(XX.XX.类名)，但是关联方法不执行（XX.XX.类名#方法名）