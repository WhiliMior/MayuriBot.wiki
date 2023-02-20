**如果您是Windows用户，那么您可以逐字跟随本教程。**

***
# 环境配置
## 1. 配置Mirai
`Mirai`是本机器人与外界沟通的桥梁。对于mirai的安装与使用，可以参考`mirai`的官方页面：[mirai的Github页面](https://github.com/mamoe/mirai)。

一般而言，如果您没有任何使用`mirai`的经历，就[启动](https://github.com/mamoe/mirai/blob/dev/docs/UserManual.md)的流程来说，只需要下载纯控制台版本，也就是这个[MCL Installer](https://github.com/iTXTech/mcl-installer)。在`MCL Installer`的Github页面中，找到页面右侧的Releases，来到[下载](https://github.com/iTXTech/mcl-installer/releases)页面。选择最新的稳定版（也就是绿色的Latest），找到适合您电脑的版本即可。

之后，只需要在您的电脑上找一个空的文件夹，把`MCL Installer`放进去，在那里运行`MCL`，无论遇到什么选项全部都按回车键Enter就好了。这样理论上再运行mcl.cmd就好了。具体的登录指令等等都可以在文档中找到。

登陆的指令是这个：login qq号 qq密码
## 2. 安装mirai-api-http
在确认您的`mirai`可以正常使用以后，请安装`mirai-api-http`。方法可以查阅该api的官方教程：[安装 | mirai](https://docs.mirai.mamoe.net/mirai-api-http/)

## 3. 安装Python
请搜索 python 3.10 安装， 并跟随教程的指引。也可以前往[python下载](https://www.python.org/downloads/)页面，找到Python 3.10.xx点击Download即可。只要是3.10大版本都可以，后面的小版本并无大碍。

## 4. 安装Poetry
本机器人使用`Poetry`来管理项目依赖。务必在`python`安装成功后再安装`poetry`。在Windows Powershell中，输入[Poetry官方](https://python-poetry.org/docs/)推荐的安装代码：
```
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```
在安装后，务必跟随官方页面的指引，将`poetry`加入到PATH。在页面上用Ctrl+F来搜索“Add Poetry to your PATH”即可找到段落。

***

# Timeline Bot配置
## 1. 下载代码到本地
代码有两种下载方式：
> ### 1. 直接下载
在本页面的首页，点击右上角的code，点击download zip。将下载下来的压缩包放到另一个与`MCL Installer`不同的文件夹中并解压。
> ### 2. 使用Git克隆
```
git clone https://github.com/WhiliMior/Timeline_Mirai_Ariadne.git
cd Timeline_Mirai_Ariadne
```
## 2. 使用Poetry安装依赖
打开Windows Powershell， 使用cd指令前往Timeline_Mirai_Ariadne所在路径。输入指令：
```
poetry install
```
## 2. 设置config.yml
在Timeline_Mirai_Ariadne路径内，您可以找到一个config.yml。  
请打开并编辑它：将最后一行的qq后的数字替换为您在`mirai`中进行登录的qq号。  
随后，复制该文件，并前往`mirai`的文件夹内，找到路径`config\net.mamoe.mirai-api-http`，粘贴之前的config.yml并覆盖。  
完成后，请打开编辑它，删除最后一行的qq即可。

***
# 启动Timeline Bot
双击Timeline_Mirai_Ariadne文件夹内的`__点我运行__.cmd`即可。
或者您也可以使用Windows Powershell，在本路径内运行该代码：
```
poetry run python main.py
```
在您看到绿色的`Successfully got session key`字段后，说明bot已经成功启动了。