# 一键安装CRMEB

## 一、概述

本方法是采用URLOS提供的一键安装命令来安装CRMEB，其特点是安装快速、便捷，无需额外配置运行环境。

## 二、URLOS介绍

URLOS是基于Docker容器的云主机管理平台，遇故障可自愈，可帮助企业轻松构建高稳定性、高可用性、高安全性的应用运行环境。URLOS功能强大，小到管理云主机，大到搭建混合云，均可开箱即用；可一键升级上万个软件。URLOS操作便捷，可轻松管理上千台服务器，一键创建网站环境，自动申请SSL证书。

## 三、环境要求

### 3.1 硬件要求

最低硬件配置：1核CPU，1G内存（1+1）

###　3.2 系统要求

推荐安装系统：Ubuntu-16.04、Ubuntu-18.04、Ubuntu-20.04、CentOS7.X、CentOS8、Debian8X、Debian9X、Debian10X的X86 64位的纯净的操作系统，强烈推荐使用Ubuntu-18.0或Debian10X。

>1、不支持ARM架构的Linux系统；
>
>2、如需使用快照备份功能，请不要使用CentOS8。

## 四、安装CRMEB

### 4.1 执行一键安装命令

```bash
curl "https://www.urlos.com/ai?appId=97&ports=80,443&domains=www.test.com" | sh
```

>1、请将安装命令中的`www.test.com`替换为自己的域名；
>
>2、支持自动申请https证书，域名必须解析，否则证书无法正常申请；
>
>3、安装完成后可能会自动重启服务器，重启过程一般需要1分钟左右，URLOS面板的登录账户与密码，请留意SSH终端中的提示信息。

### 4.2 登录URLOS获取数据库连接信息

请在防火墙（或安全组）中开放9966，9967，9968，9969端口（入站规则），然后使用浏览器访问`https://你的服务器IP:9966`或`http://你的服务器IP:9968`，默认用户名为`urlos`，密码为随机生成，请留意SSH终端中的提示信息。如安装完成后忘记密码，请参见 [初始化URLOS密码](https://www.urlos.com/urlos-document/problem/problem002.html)

登陆URLOS后点击 **网站** 菜单，找到CRMEB网站服务，点击后面的 **文件管理** 按钮，查看`database-info.json`文件获取数据库连接信息。

![输入图片说明](https://images.gitee.com/uploads/images/2021/0116/092527_38662179_1491977.png "屏幕截图.png")

![输入图片说明](https://images.gitee.com/uploads/images/2021/0116/092545_08950da6_1491977.png "屏幕截图.png")

### 4.3 访问CRMER网站，完成初始化设置

在浏览器中访问你的CRMEB网站，按安装向导指引操作，在 **创建数据** 步骤中填写数据库连接信息：

![输入图片说明](https://images.gitee.com/uploads/images/2021/0116/092604_7242962b_1491977.png "屏幕截图.png")

如果在 **创建数据** 步骤中出现以下提示：

![输入图片说明](https://images.gitee.com/uploads/images/2021/0116/092619_4a99aa14_1491977.png "屏幕截图.png")

请登录URLOS，点击 **数据库** 菜单，找到相应的数据库服务，点击后面的 **修改并部署** 按钮：

在 **设置** 下面的 **配置文件附加内容** 中填写以下信息后，点击提交即可。

```bash
sql_mode=NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION
```

![输入图片说明](https://images.gitee.com/uploads/images/2021/0116/092633_31c8353e_1491977.png "屏幕截图.png")

### 4.4 CRMEB安装完成

完成以上步骤之后，即可登录使用CRMEB

![输入图片说明](https://images.gitee.com/uploads/images/2021/0116/092650_fd6e6c1f_1491977.png "屏幕截图.png")