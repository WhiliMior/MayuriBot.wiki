**如果您是Windows用户，那么您可以逐字跟随本教程。**

***

## 1. 配置Mirai
Mirai是本机器人与外界沟通的桥梁。对于mirai的安装与使用，可以参考mirai的官方页面：[mirai的Github页面](https://github.com/mamoe/mirai)。

一般而言，如果您没有任何使用mirai的经历，就[启动](https://github.com/mamoe/mirai/blob/dev/docs/UserManual.md)的流程来说，只需要下载纯控制台版本，也就是这个[MCL Installer](https://github.com/iTXTech/mcl-installer)。在MCL Installer的Github页面中，找到页面右侧的Releases，来到[下载](https://github.com/iTXTech/mcl-installer/releases)页面。选择最新的稳定版（也就是绿色的Latest），找到适合您电脑的版本即可。

之后，只需要在您的电脑上找一个空的文件夹，把MCL Installer放进去，在那里运行MCL，无论遇到什么选项全部都按回车键Enter就好了。这样理论上再运行mcl.cmd就好了。具体的登录指令等等都可以在文档中找到。

登陆的指令是这个：login qq号 qq密码
## 2. 安装mirai-api-http
在确认您的mirai可以正常使用以后，请安装mirai-api-http。方法可以查阅该api的官方教程：[安装 | mirai](https://docs.mirai.mamoe.net/mirai-api-http/)

## 3. 安装Python
请搜索 python 3.10 安装， 并跟随教程的指引。也可以前往[python下载](https://www.python.org/downloads/)页面，找到Python 3.10.xx点击Download即可。只要是3.10大版本都可以，后面的小版本并无大碍。

## 4. 安装Poetry
本机器人使用Poetry来管理项目依赖。务必在python安装成功后再安装poetry。在Windows Powershell中，输入[Poetry官方](https://python-poetry.org/docs/)推荐的安装代码：

`(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -`

