jenkins中sonarqubescanner的分析属性模板：
sonar.language=java 
sonar.java.binaries=/root/.jenkins/workspace/test0806/target/classes/
# required metadata
sonar.projectKey=test0806
# 项目名称
sonar.projectName=test0806
# 项目版本
sonar.projectVersion=v1.0
# 源文件编码
sonar.sourceEncoding=UTF-8
# 源文件语言
sonar.language=java
# path to source directories (required)
# 源代码目录
sonar.sources=/root/.jenkins/workspace/test0806/src/main
# 单元测试目录
sonar.tests=/root/.jenkins/workspace/test0806/src/test
# Exclude the test source
# 忽略的目录
#sonar.exclusions=*/src/test/**/*
# 单元测试报告目录
sonar.junit.reportsPath=target/surefire-reports/
# 代码覆盖率插件
sonar.java.coveragePlugin=jacoco
# jacoco.exec文件路径
sonar.jacoco.reportPath=target/coverage-reports/jacoco-unit.exec
# 这个没搞懂，官方示例是配置成jacoco.exec文件路径
sonar.jacoco.itReportPath=target/coverage-reports/jacoco-unit.exec