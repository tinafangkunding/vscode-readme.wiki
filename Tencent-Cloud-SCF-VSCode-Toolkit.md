## 什么是 Tencent Cloud SCF VSCode Toolkit

Tencent Cloud SCF VSCode Toolkit是腾讯云Serverless产品的VSCode(Visual Studio Code) IDE的插件，该插件可以让客户更好的在本地进行Serverless项目开发和代码调试，并且轻松将项目部署到云端。

## 功能特性

通过该VSCode插件，你可以：
* 拉取云端的云函数列表，并触发云函数
* 在本地快速创建云函数项目
* 在本地开发、调试及测试你的云函数代码
* 使用模拟的 COS、CMQ、CKafka、API 网关等触发器事件来触发函数运行
* 上传函数代码到云端，更新函数配置

## 安装与配置

### 前置依赖

Tencent Cloud SCF VSCode Toolkit可以在Windows，Linux和MacOS中安装。在安装Tencent Cloud SCF VSCode Toolkit之前，需要确保系统中已有以下组件/信息：

- VS Code ：在[VSCode下载页面](https://code.visualstudio.com/)下载对应的IDE并安装
- Python 2.7+或Python 3.6+，以及pip
- SCF CLI ：VSCode插件借助于SCF 命令行工具进行本地函数的创建，触发和调试，可以通过`pip install scfcli` 进行组件的安装，SCF CLI 指引页面安装
- 对应的开发语言环境：当前主要支持Node.js和Python的开发环境
- 腾讯云账户

### 安装插件

1. 打开VS Code IDE
2. 在IDE左侧栏选择扩展选项，打开VS Code插件市场

![Alt text](https://main.qcloudimg.com/raw/a7e6bf1febac343694ed571bffcda587.png)

3. 在插件市场中搜索"Tencent Serverless 插件"，查看详情并点击【安装】
4. 安装完毕后，左侧栏中会展示已安装完毕的Tencent Serverless 插件。

### 配置插件
1. 打开左侧的VS Code插件，点击创建一个腾讯云用户凭证。从腾讯云控制台获取到账号的 APPID，SecretId及 SecretKey 信息，作为插件调用云API 时的认证信息。之后选择希望部署函数的地域，依次填写到VS Code插件中。

![Alt text](https://main.qcloudimg.com/raw/fca11ef6e54287f2ad400d34123872c9.png)

> 注：如你已经在SCF CLI中配置了账户信息，则不需要再次配置，即可自动获取本机存储的账户信息。

### 初始化函数项目

配置插件完毕后，可以看到对应地域的云端函数列表。点击创建一个函数，可以在本地初始化新的函数项目。

![Alt text](https://main.qcloudimg.com/raw/ff066429770ebeb8eeaca0e104a1839a.png)


依次选取函数所在的命名空间，运行时runtime，和函数名等信息。填写完毕后，列表页中会展示新建的本地函数。

### 本地触发函数项目

点击左侧列表页中的本地函数，点击【本地调用】按钮，即可对函数进行本次地测试（当前仅支持Python及Node.js函数的本地触发能力。）

![Alt text](https://main.qcloudimg.com/raw/f9d01294c4fb00b30d0ff14cd244f7fc.png)

### 本地调试函数项目

针对Node.js函数，可以利用SCF CLI的本地调试能力，结合VS Code插件进行本地调试。首先在本地编辑页面，给函数打断点。

​​![Alt text](https://main.qcloudimg.com/raw/a625eb3c81f4eb23e414ef14cfdb1533.png)

之后点击左侧列表页中本地函数，点击【开启调试模式】，并且点击【本地调用】。
![Alt text](https://main.qcloudimg.com/raw/c0d91380867a84e864df7054d6b6f96e.png)

在VS Code IDE左侧点击调试页（或ctrl+shift+D），新建调试的配置文件，并且选择SCF LocalFuncDebugger本地调试的模板。点击执行按钮，即可看到调试信息。
​​​​
![Alt text](https://main.qcloudimg.com/raw/d6539c72d90042a57fc3fa9ba866200e.png)

![Alt text](https://main.qcloudimg.com/raw/338fee7416572046cec6df6adf006561.png)

### 函数部署

本次开发、调试完毕后，可以通过插件能力将函数一键部署到云端。
在VS Code插件中，点击左侧目录树中的函数名称，在右侧页面中点击【上传函数】按钮，等待函数上传完毕。即可在云控制台列表页中查看到函数的相关信息。
![Alt text](https://main.qcloudimg.com/raw/37c46e1985e94cefaf200c9b3f61d40d.png)

### 远端函数操作

针对远端的函数，可以通过VS Code插件进行云端的触发，更改事件模板等操作。在VS Code插件中，点击左侧目录树中的云端函数名称，在右侧页面中点击【云端调用】按钮，即可在页面中查看到函数在云端运行的相关信息。
![Alt text](https://main.qcloudimg.com/raw/6bdaa2ad38e04ce6c16c51992e72aeeb.png)

