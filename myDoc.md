
idea+Springboot项目打成jar包运行步骤
1.打开idea：在idea工具底部，找到Timenal窗口
2.清除之前打过的jar：mvn package clean -Dmaven.test.skip=true
3.生成新的jar：mvn package -Dmaven.test.skip=true
4.将taget目录下找到新生成的jar包，复制到任意目录
5.新建一个启动文件(如demo.bat文件)：写如下配置
@echo off & title 窗口标题
java -jar -Dfile.encoding=utf-8 jar包路径
pause
6.双击启动
7.若要指定jar运行日志另存为其他地方
java -jar jar包名 >指定目录下文件（若改文件不存在，则自行创建）