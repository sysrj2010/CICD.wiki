#pom.xml文件上增加testng

 <dependency>
           
      <groupId>org.testng</groupId>
           
           <artifactId>testng</artifactId>
            
           <version>6.8.21</version>
       
   </dependency>


#pom.xml文件上增加jacoco插件
 <plugin>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>2.22.1</version>
                <configuration>
                    <!--导致jacoco无法执行-->
                    <!--<forkMode>never</forkMode>-->
                    <encoding>UTF-8</encoding>
                    <suiteXmlFiles>
                        <suiteXmlFile>testng.xml</suiteXmlFile>
                    </suiteXmlFiles>
                </configuration>
            </plugin>

代码中使用@Test增加测试用例，在jenkins中增加testng插件且在构建后动作中加入Publish TestNG Results 后，可以在jenkins中查看到testng的单元测试报告

-----------------------------------------------------------------------------------------------------------------------

<plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>0.8.2</version>
                <configuration>
                    <!--指定生成.exec文件的存放位置-->
                    <destFile>target/coverage-reports/jacoco-unit.exec</destFile>
                    <!--Jacoco是根据.exec文件生成最终的报告，所以需指定.exec的存放路径-->
                    <dataFile>target/coverage-reports/jacoco-unit.exec</dataFile>
                    <outputDirectory>target/coverage-reports/ui/</outputDirectory>
                </configuration>
                <executions>
                    <execution>
                        <id>jacoco-initialize</id>
                        <goals>
                            <goal>prepare-agent</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>jacoco-site</id>
                        <phase>test</phase>
                        <goals>
                            <goal>report</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>

代码中增加jacoco的插件且在jenkins构建后加入：Record JaCoCo coverage report（属性保持不变），此时可以在jenkins中查看到测试覆盖率报告

#sonar server修改用户可匿名访问，并生成token(创建项目时可直接生成)


#安装sonarqube scanner插件,jenkins的SonarQube servers中配置服务器信息（token注意使用IE浏览器创建 secrity text才可以增加token），全局配置工具中增加“SonarQube Scanner 安装” 项目，在post step阶段增加Execute SonarQube Scanner，jdk正常选择，Analysis properties内容如下方式填写：

sonar.projectKey=test0806

sonar.projectName=test0806

sonar.projectVersion=v1.0

sonar.sourceEncoding=UTF-8

sonar.language=java

sonar.sources=/root/.jenkins/workspace/test0806/src/main

sonar.tests=/root/.jenkins/workspace/test0806/src/test

sonar.java.binaries=/root/.jenkins/workspace/test0806/target/classes/

sonar.junit.reportsPath=target/surefire-reports/

sonar.java.coveragePlugin=jacoco

sonar.jacoco.reportPath=target/coverage-reports/jacoco-unit.exec

sonar.jacoco.itReportPath=target/coverage-reports/jacoco-unit.exec


至此，在sonarqube页面上可以正常查看到测试覆盖率的数据