# 1. 目录结构
## （1） 带Demo.pro显示的目录结构
![创建目录工程](https://github.com/aeagean/QtSql/blob/1.0/Demo/Resources/directoryStructure.png)
### 设置为子工程 *TEMPLATE = subdirs*
### 设置子工程的目录（子项目）QtSql与DemoSub *SUBDIRS += QtSql DemoSub* 
### 设置顺序编译 *CONFIG += ordered*
#### 注： 
##### （1） QtSql与DemoSub必须在子工程Demo.pro目录下;
##### （2） QtSql与DemoSub下的pro文件与目录对应，即QtSql目录下pro文件为*QtSql.pro*而DemoSub目录下pro文件为*DemoSub.pro*。
## （2） Qt下显示的目录结构 
![创建目录工程](https://github.com/aeagean/QtSql/blob/1.0/Demo/Resources/directoryStructure2.png)
## （3） linux下的目录结构（注： 这里的QtSql使用了软链接，如果在其他项目需要git clone项目下来）
![创建目录工程](https://github.com/aeagean/QtSql/blob/1.0/Demo/Resources/directoryStructure3.png)
# 2. 一些关键文件的定义
## （1） 由于QtSql作为库文件使用以供给其他子工程使用（DemoSub子工程），一般子工程模块是这样的，建立多个子工程库，以单个子工程调用，如果有QtJson子工程，那么一般就是编译成库被（DemoSub子工程使用）
## （2） 这里QtSql.pro定义为静态编译
![QtSql.pro文件](https://github.com/aeagean/QtSql/blob/1.0/Demo/Resources/QtSql_pro.png)
![QtSql.pri文件]（https://github.com/aeagean/QtSql/blob/1.0/Demo/Resources/QtSql_pri.png）
# 2. main.cpp调用子工程接口 
![main.cpp调用子工程接口](https://github.com/aeagean/QtSql/blob/1.0/Demo/Resources/main_cpp.png)
# 3. 程序运行截图
![程序运行截图](https://github.com/aeagean/QtSql/blob/1.0/Demo/Resources/output.png)
