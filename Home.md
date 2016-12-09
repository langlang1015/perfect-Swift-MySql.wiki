一、软件环境
1、安装homebrew 终端命令行
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
2、使用mysql
brew install mysql
3、 工具
postman（接口请求工具）
xampp（一键启动数据库）
sequel pro （数据库界面化管理工具，很直观的看到你数据库数据的变化）
二、工程搭建 
1、clone例子工程PerfectlySoft到本地

git clone https://github.com/PerfectlySoft/PerfectTemplate.git

2 找到例子工程文件夹 打开里面的Package.swift文件 将代码改成下面这样

import PackageDescription

let package = Package(
name: "PerfectTemplate",
targets: [],
dependencies: [
    .Package(url: "https://github.com/PerfectlySoft/Perfect-HTTPServer.git", majorVersion: 2, minor: 0),
    .Package(url:"https://github.com/PerfectlySoft/Perfect-MySQL.git", majorVersion: 2, minor: 0)
])

3 cd 到 PerfectTemplate文件夹里 执行
swift package generate-xcodeproj
4 打开PerfectTemplate，发现熟悉的xcodeproj，用xocde打开，编译 然后报错
5 解决方法
 错误一
Header '/usr/local/include/mysql/mysql.h'
这个错误是因为我们存放mysql.h文件的路径和它引用的路径不同。用Homebrew安装的MySQL路径确实是正确的。
解决方法：
点击Finder，选择前往文件夹，进入/usr/local目录下，你会发现有mysql文件夹，在文件夹里找到对应mysql.h得到目录，将报错的module.modulemap文件中的路径修改成你自己的路径就可以了。这里我自己最后的路径是/usr/local/mysql-5.7.15-osx10.11-x86_64/include/mysql.h

 错误二
ld: library not found for -lmysqlclient for architecture x86_64
解决方法:
在Target中找到MySQL，找到Library Search Paths中加上mysql文件夹下的lib的文件夹路径。我的是/usr/local/Cellar/mysql/5.7.16/lib
在Target中找到PerfectTemplate找到Other Linker Flags 加上-L/usr/local/Cellar/mysql/5.7.16/lib其中在lib目录下能找到对应的mysqlclient文件。
6 编译通过 运行打印出
[INFO] Starting HTTP server on 0.0.0.0:8181 with document root ./webroot 然后打开浏览器访问localhost:8181 看到hello word 本地服务器搭建成功

原文链接：http://www.jianshu.com/p/c117294e2442