劝退：DOCKER 最大的方便是点几下手机就可以不用管了，而脚本需要电脑，有时候想起来的时候没有电脑，有电脑了又忘了，**适合之前就一直在用 docker 干其他事情的人，不适合专门为此搭建 docker 的人**。实际上 docker 版除了不跳出任何网页窗口外，其实也不省事，就算是做好定时任务，或者命令，也得每天拿手机登录一下，而且还没有浏览器插件，或者源码运行的效率高。每天能开电脑的还是用浏览器插件，或者源码运行的比较好。docker 版比较适合有 vps 主机，群辉，软路由之类 24 小时开机的，并且自己爱折腾的小伙伴。

# 了解 Docker

Dokcer 运行方式适用于服务器，云主机，路由器，树莓派等 7x24 运行的设备上。

如果您不具有类似设备请选择其他[方式运行](https://github.com/TechXueXi/TechXueXi/wiki#-%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95--%E6%9B%B4%E6%96%B0%E6%96%B9%E6%B3%95--%E4%B8%8B%E8%BD%BD%E5%9C%B0%E5%9D%80)。

> 如果您对 docker 不甚了解，推荐阅读：

[一张脑图整理 Docker 常用命令](https://segmentfault.com/a/1190000038921337)

[Docker 常用命令](https://www.cnblogs.com/me115/p/5539047.html)

[Docker 常用指令](https://zhuanlan.zhihu.com/p/345100231)

# Docker 地址

Docker 仓库地址：https://hub.docker.com/u/techxuexi/

## 版本说明

由于 CPU 有 `X86` 和 `ARM` 两种架构([他们的区别](https://www.zhihu.com/question/63627218))，所以仓库也同样分为两个架构版本 `amd64`(即 x86-64) 和 `arm64`。

> 查看 CPU 架构

在控制台中输入 `hostnamectl`：

如果显示 `Architecture: x86-64` ，请使用[AMD64 版本](https://hub.docker.com/r/techxuexi/techxuexi-amd64)的仓库

如果显示 `Architecture: arm64` ，请使用[ARM64V8 版本](https://hub.docker.com/r/techxuexi/techxuexi-arm64v8)的仓库

如果显示 `Architecture: arm32` ，请使用[ARM32V7 版本](https://hub.docker.com/r/techxuexi/techxuexi-arm32v7)的仓库

一般情况下，Windows 电脑/服务器，部分路由小主机都是 x86 架构。Mac M 系列 CPU，树莓派等，为 arm 架构。

## 关于 Tags

所有版本的库都包含 `latest` 和 `dev{number}` 两种 tag

`latest` 为当前的稳定版本。更新频率较低。追求稳定的用户建议选用这个 tag

`dev{number}` 为开发版本 `{number}` 为版本号，如 `dev79`。
开发版更新频率较快，新功能较多，追求新功能，且有一定问题处理能力的用户，可以选择这个 tag。

## 拉取镜像文件

> 首先确定好您的 CPU 架构和您期望的 Tag，使用 `docker pull`命令拉取镜像，您也可以在相应的仓库，Tags 标签中，期望的 Tag 后面直接复制命令使用。

完整的指令应为：`docker pull techxuexi/techxuexi-{amd64/arm32v7/arm64v8}:{tag}`

如：

`x68-64`系统，用 `开发板79` 镜像

```
docker pull techxuexi/techxuexi-amd64:dev79
```

`arm64`系统，使用 `稳定版` 镜像

```
docker pull techxuexi/techxuexi-arm64v8:latest
```

# 快速上手

> 以下示例以 `x68-64` 系统，用 `稳定版` 镜像作为参考，请按需修改

## 从 shell 命令开始运行


使用APP推送：

```shell
docker run \
  -ti --rm \
  --name=techxuexi \
  --shm-size="2g" \
  -e "AccessToken=***" \
  -e "Secret=***" \
  -e "ZhuanXiang=True" \
  -e "Pushmode=1" \
  -e "CRONTIME=25 16,0 * * *" \
  -e "Scheme=dtxuexi://appclient/page/study_feeds?url=" \
  techxuexi/techxuexi-amd64:latest

```
APP推送参数设置请看: [设置推送方式](https://github.com/TechXueXi/TechXueXi/wiki/Docker%E8%BF%90%E8%A1%8C#docker-%E5%8F%82%E6%95%B0)


使用网页面板：
```shell
docker run \
  -ti --rm \
  --name=techxuexi-web \
  --shm-size="2g" \
  -e "ZhuanXiang=True" \
  -e "Pushmode=6" \
  -p "9980:80" \
  docker.mirror.aliyuncs.com/techxuexi/techxuexi-amd64
  
  # 在前面加 docker.mirror.aliyuncs.com 可以更快速拉取镜像
  # 不指定TAG，docker会默认使用 lates
```
> 运行成功后, 打开浏览器, 输入docker机器的IP:9980既可查看网页控制台 *如 127.0.0.1:9980*

## 从 Docker-compose 文件开始运行

> \*需要安装*docker-compose*

1. 创建 docker-compose.yml 文件，以网页面板内容为参考

    ```yaml
    version: "3.6"

    services:
        techxuexi:
            image: techxuexi/techxuexi-amd64
            container_name: techxuexi-web
            # 自动重启
            restart: always
            # 挂载目录
            volumes:
                - ./xuexi:/xuexi/user
            # 打开的端口
            ports:
                # 打开9980端口，访问 http://ip:9980 进行控制
                - 9980:80
            # 设置共享内存2g（shared memory）,减少chrome崩溃
            shm_size: 2gb
            # 环境变量
            environment:
                # 将在每天0：25和18：25自动运行一次学习，防止忘记点UID开始学习
                - CRONTIME=25 18,0 * * *
                # 每6小时运行一次
                # - CRONTIME=25 */6 * * *
                # 打开专项答题
                - ZhuanXiang=True
                # 信息推送模式：网页模式
                - Pushmode=6
                # 以下爱参数网页模式不需要，其他模式请根据实际情况修改
                # - "AccessToken={token}"
                # - "Secret={密钥}"

    ```
2. 运行 `docker-compose up -d` 启动容器

- 注意：

  根据个人需求修改 `命令参数` 和 `配置文件`

> 请不要无脑照搬，需要修改。**请阅读本文档所有内容后再操作**

# 从头开始
## 安装docker

参考 https://docs.docker.com/engine/install/ 

以Debian为例：
在shell中依次执行
```shell

sudo -i # 获取root权限
apt-get update
apt-get install curl
curl -fsSL get.docker.com -o get-docker.sh
sh get-docker.sh --mirror Aliyun
```
### *安装docker-compose
 
通过安装 *docker-compose* ，通过编辑 *docker-compose.yml* 文件配置各项目参数，方便维护管理，实现更多高级功能

以Debian为例：

```
apt-get update
apt-get install docker-compose

```

# Docker 参数

Docker 运行时添加`环境变量`，`端口映射`，`目录映射`等参数，可以实现程序的自定义功能。是 docker 的运行更符合您的个性需求。

通过设置各种参数，就可以将运行所产生的信息（例如登录链接/二维码、学习完成情况等）推送到您的手机或电脑，以完成登录、学习操作。

以网页面板模式为例

1. 配置环境变量 `Pushmode=6` ，以选择网页面板模式
2. 容器内的 `80` 端口映射到宿主机 `9980` 端口，容器内端口必须使用 `80` 端口，而宿主机端口可以任意指定
3. 配置环境变量 `ZhuanXiang=True` ，打开专项答题
4. 使用 `--shm-size=2g` 设置共享内存(shared memory)为2g, 减少chrome崩溃
5. 使用 `-d` 以指定后台运行
5. 使用 `restart=always` 以指定使用重启策略:如果容器停止，自动重启容器。

有以下几种方法进行设置
- 1. 指定 *docker run* 参数 ，传入环境变量
  ```shell
  docker run -d \
    -e "ZhuanXiang=True" \
    -e "Pushmode=6" \
    -p "9980:80" \
    --name=techxuexi-web \
    --shm-size=2g \
    --restart=always \
    docker.mirror.aliyuncs.com/techxuexi/techxuexi-amd64

    # 在前面加 docker.mirror.aliyuncs.com 可以更快速拉取镜像
    # 不指定TAG，docker会默认使用 lates
  ```

- 2. 通过 *docker-compose.yaml* 文件 ，传入环境变量
  ```yml
  services:
    techxuexi:
        image: docker.mirror.aliyuncs.com/techxuexi/techxuexi-amd64
        container_name: techxuexi-web
        restart: always
        shm_size: 2gb
        ports:
            - 9980:80
        environment:
            - Pushmode=6
            - ZhuanXiang=True

  ```
  运行 `docker-compose up -d` 命令, 后台运行
  > 以上两种方法是等效的,请选择合适的方法运行


- 3. 通过修改 */xuexi/user/settings.conf* 文件配置

  ```conf
  include required(file("../config/default_template.conf"))
  # 以上为该文件的默认内容，请勿随意修改

  addition {
    Pushmode="6"
  }
  ```
    详细配置请参考: [配置文件介绍](https://github.com/TechXueXi/TechXueXi/wiki/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6) 


    由于无法直接访问docker容器内的文件，通常会使用以下方式将容器内的某个目录映射到宿主机文目录中，这样的操作有很多优点：

    1. 方便配置
    2. 重置容器不会丢失配置


    主要通过以下方式进行目录挂载

    - 在运行时使用命令 `docker run  -v "/path/to/:/xuexi/user" (其他内容)` ，进行挂载
    - 通过配置 *docker-compose.yml* 文件进行挂载
      ```yml
      services:
        techxuexi:
            image: techxuexi/techxuexi-amd64:dev
            volumes:
                - /path/to/:/xuexi/user
            (其他内容)
      ```
    这样，我们就可以访问宿主机中的 */path/to/* 文件夹修改配置文件，你可以使用小数点 `.` 代替当前文件夹，如 `- ./xuexi:/xuexi/user`


往往还需要设置更多的信息，才可以正确的进行推送，目前支持的的推送方式和所需设置如下：

|*Pushmode*|推送方式|所需环境变量|获取方式|详细说明|推送方式特点|
|:-:|:-:|:-:|:-:|:-:|:-:|
|0|不开启|||||
|1|钉钉|*token* *secret*|[钉钉开放平台](https://developers.dingtalk.com/document/app/custom-robot-access/title-72m-8ag-pqw)|[钉钉机器人](##钉钉机器人) |配置较麻烦，小白慎入此坑|
|2|微信|**\*在配置文件中设置**|[微信公众平台接口](https://mp.weixin.qq.com/debug/cgi-bin/sandbox?t=sandbox/login)|[微信公众号（测试版）](##微信公众号)|配置麻烦，但支持指令，小白慎入此坑|
|3|Server酱|*token*|https://sct.ftqq.com/|[Server 酱](##server-酱)|配置简单|
|4|pluspush|*token*|http://www.pushplus.plus||配置简单|
|5|telegram|*token* *secret*|[`@BotFather`](https://t.me/BotFather) |[Telegram Bot](##Telegram-Bot)|推荐方式。支持指令。只是配置的话，简单，配置难度在翻墙上。暂时不支持修改 tg 网址的代理方式|
|6|网页|*IP* *端口*| `http://ip:port` |[Web 网页控制台](##web-网页控制台)|推荐方式。有公网IP时使用。配置较麻烦，小白慎入此坑|



## 参数列表

- `Nohead` 无窗口模式 默认值`True`，Docker 不要修改此参数
- `Pushmode` 消息推送模式：

  > 0 不开启

  > 1 钉钉（仅支持消息推送）

  > 2 微信 (支持消息推送，支持模板推送，支持指令互动，支持子账号，不支持图片)

  > 3 Server 酱 (支持消息推送，支持图片推送)

  > 4 pluspush (支持消息推送，支持图片推送)

  > 5 Telegram Bot (支持消息推送，支持图片推送，支持指令交互，需要翻墙)

  > 6 WebPage (可视化界面互动)

- `AccessToken` 机器人授权参数。具体方法参见下方 bot 指南
- `Secret` 机器人的授权密钥
- `ZhuanXiang` Docker 是否进行专项答题，默认 False。Docker 模式下改成 `True` 也可以进行专项答题。如果经常遇到视频题目，或者经常答题失败，建议关闭
- `Single` Docker 多账号时会默认同时学 xi。如果主机性能欠佳，或者内存不足，建议设置为 `True` ，多个账号会依次学习。
- `Scheme` 机器人给您发送链接时会附加 Scheme 标识，手机端使用浏览器打开该链接，可以拉起系统内指定 APP，更详细说明在本节末。
- `TZ` 时区设置，默认值`Asia/Shanghai`
- `CRONTIME` Cron 参数，默认是`30 9 * * *`，即每天早上 9:30 执行 ,可以把 Cron 表达式放到[这里去验证](https://crontab.guru/)
- `Sourcepath` 项目源，默认是`https://github.com.cnpmjs.org/TechXueXi/TechXueXi.git`
- `pullbranche` 项目分支，默认是`dev`，后续可能会变为`master`
- `islooplogin` 循环参数，默认`False`，当设置为`True`的时候，如果扫码超时会一直尝试循环获取新的扫码，考虑到微信公众号推送有次数限制，慎用
- `MaxScore` 达到指定分数停止学习（未实现，开发团队成员可查看 https://github.com/orgs/TechXueXi/projects/2#card-70976956 ）

如上所见，Docker 拥有繁多的环境变量和配置，但并不是每个都是必要的，或者这些配置还是无法满足您的个性需求，所以我们在程序中填了加[配置文件](https://github.com/TechXueXi/TechXueXi/wiki/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)以满足您的个性化需求。如 错题最大尝试次数，微信公众号配置，错题反馈，Telegram 配置等。

> Scheme 的进一步说明

Scheme 是一种 APP 识别标识，就像是点了资源连接(thunder://)就能打开迅雷，点击 QQ 按钮就会打开 QQ 一样。

学 xi 强国 App 注册的标识是 `dtxuexi://` ,点击这个链接，系统就会主动打开强国 APP，并传递后续的参数。

那么完整的强国登录 scheme 是这样`Scheme=dtxuexi://appclient/page/study_feeds?url=http...`，这段地址就是告诉系统要打开强国 APP，并使强国 APP 访问`url`后面的地址。

所以，环境变量 Scheme 的建议配置为：

```
Scheme = dtxuexi://appclient/page/study_feeds?url=
```

由于很多机器人无法把 `dtxuexi://` 开头的地址识别为有效的链接，所以无法直接点击跳转，需要复制到系统浏览器中打开(微信模板登录，钉钉消息支持直接识别)，所以可以采用跳板的方式。

跳板就是通过正规的网页进行 scheme 跳转，一个最简单的跳转网页如下

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>login</title>
    <script>
      window.location.href =
        'dtxuexi://appclient/page/study_feeds' + window.location.search
    </script>
  </head>
  <body></body>
</html>
```

把它放到一个可访问的服务器上：如 http://你的服务器域名/login.html

`Scheme` 配置为

```
Scheme = http://你的服务器域名/login.html?url=
```

不会或者不想自己搭建，可以使用我们提供的：

```
Scheme = https://techxuexi.js.org/jump/techxuexi-20211023.html?
```

但是不保证稳定。https://techxuexi.js.org 这个地址已经被国内浏览器加进黑名单了 ~~中国大陆官方认证~~ ，默认浏览器不要用国内的，不然提示危险网页。现在 gfw 还没墙，只是国产浏览器的黑名单屏蔽。

其他的设置方法去群里交流吧。

## 映射端口/目录

将 Docker 容器的端口或者目录进行映射，可以方便管理或访问容器的数据。

- `/xuexi/user` 目录，存放了用户的自定配置文件、数据文件及日志文件。
- `80` 端口，WebPage 的访问接口。
- `8088` 端口，微信机器人接受服务器消息的接口

# Docker 命令运行

注意短横线和冒号的位置。

```shell
docker run -e "AccessToken={token}" -e "Secret={密钥}" -d --name={容器名称} techxuexi/techxuexi-amd64:{tag}
```

上面命令的解释：

```shell
docker run -e "参数1=参数值1" -e "参数2=参数值2" -e "参数3=参数值3" -d --name={容器名称} techxuexi/techxuexi-amd64:{tag}
```

请不要无脑照搬，需要修改。**请阅读本文档所有内容后再操作**

> Docker 参考运行命令：

使用钉钉推送：

```
docker run \
  -e "AccessToken=***" \
  -e "Secret=***" \
  -e "ZhuanXiang=True" \
  -e "Pushmode=1" \
  -e "Scheme=dtxuexi://appclient/page/study_feeds?url=" \
  -v /volume1/docker/xuexi/user:/xuexi/user:rw \
  -d --name=techxuexi --shm-size="2g" techxuexi/techxuexi-amd64:latest
```

使用 Telegram 推送 （推荐，但是需要翻墙）:

```
docker run \
  -e "AccessToken=***" \
  -e "Secret=***" \
  -e "ZhuanXiang=True" \
  -e "Pushmode=5" \
  -e "Scheme=https://techxuexi.js.org/jump/techxuexi-20211023.html?" \
  -v /volume1/docker/xuexi/user:/xuexi/user:rw \
  -d --name=techxuexi --shm-size="2g" techxuexi/techxuexi-amd64:latest
```

# 群晖 Docker 设置


> 推荐通过ssh链接群晖使用 `docker run` 或者 `docker-compose` 指令运行，用群晖界面直接设置会导致共享内存不足，进而会导致chrome崩溃，崩溃也有解决办法，就是ssh进去找到docker容器的配置文件进行修改。脱了裤子放屁~

Docker 的安装就不赘述，直接从搜索注册表开始

在注册表中搜索`techxuexi`根据你的版本，选择 arm 或者 amd 进行下载

![image](https://user-images.githubusercontent.com/91232777/134791915-2a49ff12-56ed-4808-8400-58c5c491757b.png)

下载完成之后，到镜像中双击启动

![image](https://user-images.githubusercontent.com/91232777/134791968-1f206822-2d67-496c-884d-7ec51d446b85.png)

点击`高级设置`

- 映射虚拟目录 `可选`，此操作方便修改 config 文件

  点击`添加文件夹`

  文件夹选择群晖里创建的某个文件夹，挂载路径输入`/xuexi/user`

  ![image](https://user-images.githubusercontent.com/91232777/134792036-88d34874-6be0-4fc9-b733-cfa8d82c2804.png)

- 设置环境变量 各个变量具体值参照上方说明

  建议根据个人需求设置`AccessToken`、`Secret`、`Pushmode`、`CRONTIME`。其他值不建议更改。
  
  ![image](https://user-images.githubusercontent.com/91232777/134792091-e2e504cb-4bb6-44ff-86fc-783cd3508a44.png)

设置完成之后，下一步运行即可。

![image](https://user-images.githubusercontent.com/91232777/134792177-0465276b-00ef-4513-9cc7-c39f253d82b0.png)


# 通知机器人配置

所有机器人都支持多账号学 xi，具体方式参见各个机器人详细说明。

不支持指令的 bot，可以通过删除`/xuexi/user/cookies.json`文件，重启程序，进行下一个账号的登录。

每次添加`新账号`时才需删除该文件

## 钉钉机器人

特点：

> 支持消息推送

> 支持 Scheme 识别

接入方式请参考 https://developers.dingtalk.com/document/app/custom-robot-access/title-72m-8ag-pqw

1. 在群里添加添加机器人

   PC端钉钉-群设置-智能群助手-添加机器人-自定义

   输入机`器人的名字`,勾选`加签`,并复制密钥。

   点击完成，然后复制`Webhook`栏位 ，然后复制`access_token=`后面的全部字符。

   ![image](https://user-images.githubusercontent.com/91232777/140475873-e3e29d23-7a93-4cce-94a6-6334c31867ab.png)

2. 设置环境变量
   - `Pushmode`为`1`
   - `AccessToken`为 Webhook地址中的`access_token`
   - `Secret`为加签步骤中的`密钥`

3. 启动Docker

## 微信公众号

使用注意，公众号有每天消息数量限制，请勿频繁调戏 bot。

公众号的消息目前分为

- `直接回复` 无限制
- `客服消息` 每天大概 80
- `模板消息` 未知

特点：

> 支持消息推送

> 支持模板推送

> 支持 Scheme 模板识别

> 支持指令互动

> 支持多用户/子用户

指令：

- `/help` 显示帮助消息 _（无限制）_
- `/init` 初始化订阅号菜单，仅需要执行一次
- `/add` 添加新账号,登录新账号
- `/bind` 绑定账号 _（无限制）_ 如：/bind 账号编码 学 xi 编号
- `/unbind` 解除绑定 _（无限制）_ 如：/unbind 账号编码
- `/list` 获取全部账号信息
- `/update` 更新程序

**指令只有管理员可以使用**

目录功能：

- `开始学xi` 开始当日学 xi
- `我的-账号编码` 获取微信 openid，给管理员，以进行账号绑定。
- `我的-今日积分` 获取当天的分数。

> 目前已知问题：子账号失效之后，`开始学xi`会将登录消息发给主账号，当前请使用`今日积分`获取登录链接

### 微信配置

1. 微信登录[微信公众号号测试账号申请](https://mp.weixin.qq.com/debug/cgi-bin/sandbox?t=sandbox/login)
2. 扫码登陆后，系统将会分配一个测试公众号，如下图

    ![image](https://user-images.githubusercontent.com/91232777/139524259-5ec2fedf-6857-4c9c-ad68-cca23e5db299.png)
3. 下拉到`测试号二维码`，扫码关注公众号，**并给公众号发任意消息**
4. 成功后将看到你的微信号

    ![image](https://user-images.githubusercontent.com/91232777/139524350-f99d6754-080d-4d93-8879-48868da3ee06.png)
5. 在`/xuexi/user/settings.conf`中添加微信配置
   ```
   addition {
      wechat{
          appid = "第2步中获取的appid"
          appsecret = "第2步中获取的appsecret"
          openid = "第4步中获取的微信号"
      }
   }
   ```

> 完成以上配置，微信就可以给你发送消息了，如果想跟微信互动，请继续执行下面步骤

### 微信进阶设置

以下操作适用于有公网 IP，且需要跟微信互动的用户

1. 修改上面第五步中的配置文件追加`token`属性。token 用于验证请求，随意填写 8~16 位字符即可，也可以到[这里](https://www.toolzl.com/tools/createString.html)生成，_不要勾选字符_
   ```
   addition {
      wechat{
          appid = "第2步中获取的appid"
          appsecret = "第2步中获取的appsecret"
          openid = "第4步中获取的微信号"
          token = "随机字符串"
      }
   }
   ```
2. 在【接口配置信息】中填入`URL`和第 1 步的`token`。

   ![image](https://user-images.githubusercontent.com/91232777/143664914-96d4e0fa-6224-4cf9-8ac0-967a4a0d86e2.png)

   URL：`http://你的域名或IP地址:端口号/wechat`

   容器的内部端口是 `8088` 请映射到本地端口，并开启防火墙。

   > 端口号】是你从 docker 中映射出来的本地端口号，记得在路由器或防火墙中开启端口转发。访问链大概为：`微信--端口A-->路由--端口B-->docker--端口8088-->程序`。
   > 这里要填写的就是`端口A`。

3. 点【提交】，如果提示`token验证失败`,要么端口不通，要么 docker 没启动监听，就不用往下看了。

   端口不通：检查 Docker 映射的内部端口是不是 8088，检查本地端口是否被占用，检查防火墙是否放行本地端口

   监听没启动：检查容器内的进程是否存在`wechatListener.py`，不存在，请重启容器，或者手动执行

   ```
   nohup /usr/local/bin/python /xuexi/wechatListener.py >> /xuexi/user/wechat_listener.log 2>&1 &
   ```

#### 微信的使用

> 恭喜你完成所有配置，下面开始介绍功能的使用

配置成功之后，给公众号发送`/help`即可获得答复，如果没有，检查第一步中的 openid 是不是你的微信号。**只有主账号才能使用指令**

首先，给公众号发送 `/init` 初始化订阅号菜单,操作成功后等菜单出现，或者重新关注微信号，即可看到菜单

![image](https://user-images.githubusercontent.com/91232777/139573137-141675e4-8939-4ce4-8cff-4432e7ff6fd8.png)

点击`我的-账号编码`获取微信号编码。

发送`/add` 登录学 xi 账号，登录完成后获得 `数字ID_昵称`登录成功的消息。

发送`/bind 微信编码 数字ID` 吧微信号和学 xi 账号绑定。如`/bind gw_djahdhfs 155555555`,不要有多余的空格。可以重复绑定，最后绑定的账号有效。

点`开始学xi`即可开始今天的学习。

`我的-今日积分` 获取今天学习积分。

### 其他账号绑定

1. 让`用户A`先关注你的公众号。然后点击`账号编码`，并将编码给你。
2. 给你的公众号发送`/add`指令，让`用户A`登录。你可以获得 ta 的数字 ID
3. 给你的公众号发送`/bind 用户A的账号编码 用户A的数字ID`绑定成功后，`用户A`就可以自己学习和查分了。

`\unbind 微信编码` 解绑指定用户。

### 微信模板的使用

由于测试号的额度都有限制，所以将部分信息换方式发送，以降低某个额度用尽

1. 在【模板消息接口】中添加两个模板。
   
   ![image](https://user-images.githubusercontent.com/91232777/139628474-0fef3561-dc98-4fbd-b80e-7462bdf9cc6a.png)

   标题和内容任意，但是要保留`{{XXXX.DATA}}`。

   登录模板

   `{{name.DATA}} 需要登录， 如果页面不显示，请点击右上角，使用系统默认浏览器打开 `

   今日得分模板

   `{{score.DATA}}`

2. 将`模板ID`复制，并添加到配置文件中

   ```
   addition {
      wechat{
          appid = "第2步中获取的appid"
          appsecret = "第2步中获取的appsecret"
          openid = "第4步中获取的微信号"
          token = "随机字符串"
          login_tempid = "登录模板ID"
          score_tempid = "得分模板ID"
      }
   }
   ```

   **注意：** 复制 ID 的时候记得删除前后端的空格！！！删除空格！！！

登录模板配合`Scheme`环境变量 _移动端_ 和 _Windows11_ 可以直接拉起强国 APP。

## Server 酱

特点：

> 支持消息推送

> 支持图片推送

接入参考 https://sct.ftqq.com/

## pluspush

特点：

> 支持消息推送

> 支持图片推送

接入参考 http://www.pushplus.plus

## Telegram Bot

特点：

> 支持消息推送

> 支持图片推送

> 支持指令互动

> 支持 http 和 socks5 代理

缺点：

> 需要翻墙

**注意，用学习强国官方软件及网页时关闭翻墙软件**。但是 telegram 推送需要翻墙。

**bot 使用代理说明：进入容器内找到 user/settings.conf，根据本库的 default_template.conf 文件里 addition 附加功能-telegram 的相关内容复制进去、填写好保存即可。）**
支持 http 和 socks5 两种代理方式

### 配置

1. 在 Tg 中搜索[`@BotFather`](https://t.me/BotFather)，发送指令`/newbot`创建一个 bot
2. 获取你创建好的 API Token 格式为`123456789:AAaaaa-Uuuuuuuuuuu`,要完整复制**全部内容**
3. 在 Tg 中搜索[`@userinfobot`](https://t.me/userinfobot)，点击`START`，它就会给你发送你的信息，记住 Id 即可，是一串数字。
4. 跟你创建的 bot 会话，点击`START`，或者发送`/start`
5. 将第 2 步获取的 token 放在`AccessToken`中，第 3 步获取的 Id 放到`Secret`中，`Pushmode`设置为 5。

增加 telegram bot 指令支持

`/help` 获取帮助

`/learn` 开始学习，`/learn 张三` 指定账号学习

`/list` 获取账号列表，获取有效的 cookie 列表，显示过期时间，并显示当天学习积分。

`/add` 添加新账号，只添加账号，不会立即学习

`/update` 更新本地代码， `/update`指令支持参数 如`/update --rebase`

**要做好分流**

### TG 详细步骤：
1. 准备环境
（1）已翻墙的路由器（硬路由. 软路由均可）；
（2）既然已翻墙，路由器肯定有相关软件，比如 ssr，clash 等，这些软件一般自带 http 或者 socks 代理服务（有些需要自己在配置文件里把 allow lan 设为 true）
（3）docker。docker 可以建在翻墙的路由器里（这样上面（2）的代理服务就不需要了），也可以建在不翻墙的设备上（需要代理服务）
2. 打开 https://t.me/BotFather ，发送`/newbot`，这时候第一步问你什么昵称，随便设置，比如 xuexi；第二步问你什么 ID，这时候必须设为一个其他人没用过的 ID，比如 techxuexi_bot（这个其实已经用过，此处仅作为步骤说明）。完了之后会获取一串很复杂的代码，这就是所谓的 AccessToken
3. 打开 https://t.me/userinfobot ，点击对话，马上就会给你一串数字（我猜测是 TG 的用户 ID，类似以前我们的 QQ 号，这个不像 AccessToken，永远不会变），这串数字就是 Secret
4. 打开 https://t.me/techxuexi_bot （这个注意要替换成你自己设置的 ID），点击对话，或者发送/start，这个机器人就启用了，以后交互都在这个机器人，前面两个 BotFather. userinfobot 就没用了，但也别去删除
5. 用记事本建立一个 `docker-compose.yml`，内容如下（括号部分为说明，实际用的时候通通删掉）：

```
version: '3.5'
services:
  xuexi:
    image: techxuexi/techxuexi-amd64: dev80（A. amd64 还是其他根据你自己路由器的 CPU 选择，见 https://hub.docker.com/u/techxuexi；B. 现在没有 latest，暂用 dev80 过渡）
    container_name: xuexi
    restart: unless-stopped
    volumes:
       - ./user:/xuexi/user
    environment:
      - AccessToken=AAA（步骤 2）
      - Secret=BBB（步骤 3）
      - Pushmode=5
      - CRONTIME=0 7 * * *（自己改，我设为每天 7 点钟推送）
      - ZhuanXiang=True
      - Scheme=https://techxuexi.js.org/jump/techxuexi-20211023.html?
    build:
      context: .
      shm_size: '2gb'
    shm_size: '2gb'
```

6. winscp 进入路由器的 root 文件夹（如果用 root 登录的话），在 root 文件夹里新建 xuexi 文件夹，把步骤 5 生成的 docker-compose.yml 放入 xuexi 文件夹里，在学习文件夹里再新建一个空白的 user 文件夹。
7. putty 登录路由器（root），分别执行：

`cd xuexi`

`docker-compose up -d`

这时候开始拉取并新建 xuexi 容器，有可能第一次会报错（xxx 文件夹不存在之类），不用管，再执行一遍 `docker-compose up -d` 即可
8. 根据步骤 1 准备环境里的说明，如果你 docker 是建在已翻墙的路由器里，这时候就不用继续看下去了（你的机器人应该已经推送消息了），记得把分流做好，否则学习强国一直在用代理学习的话会有问题
如果 docker 建在不翻墙的设备里，接下去设置代理：
步骤 6 不是建了 user 文件夹么，步骤 7 新建 xuexi 容器成功后，会发现 user 文件夹多了一个 `settings.conf`，里面只有一行字
`include required(file("../config/default_template.conf"))`
在这行字下面加入以下内容：

```
addition {
    telegram {
        send_qrimage = 0 # Telegram Bot 发送登录二维码 1 发送，0 不发送
        bot_token = "AAA" # Telegram Bot 的 token
        user_id = "BBB" # bot 管理员的数字 ID
        use_proxy = true #是否启用代理 true 启用，false 关闭
        # 代理地址
        # http 代理 proxy = "http://127.0.0.1:3128"
        # socks5 代理 proxy = "socks5://user: password@127.0.0.1:3128"
        proxy="http://192.168.1.1:7890" # 根据上面两行的写法把自己翻墙路由器的代理地址写进去
    }
}
```

这时候你的机器人应该开始推送消息了，没的话重启一下 xuexi 容器，再没有的话要检查你的代理写的是不是有问题。希望大家能看懂。

## Web 网页控制台
特点：

> 无需繁琐配置

> 支持消息推送

> 支持图片推送

> 支持指令互动

> 支持多账户

> 支持退出

缺点：

> 最少每两天手动打开网页检查登录

> 最少每两天按时打开网页检查学习

> 所有人都可以管理学习界面

> 无公网需内网穿透

> *user_status.json* 文件经常出问题，需要经常检查。

打开网页控制台方法：

1. 直接传入 "Pushmode=6" 环境变量 *推荐
2. 在 */xuexi/user/settings.conf* 文件结尾添加 `addition.Pushmode="6"`

    ```conf
    include required(file("../config/default_template.conf"))
    # 以上为该文件的默认内容，请勿随意修改

    addition {
        Pushmode="6"
    }
    ```
3. 使用其他模式时，运行 `docker exec techxuexi-wx python3 webserverListener.py` 
    - *techxuexi-wx* 为你的容器名称或ID，你可以用 `docker ps` 命令列出你的容器

> 注意，你需要将80端口映射到容器外部


当运行成功后，网页控制面板的地址就是 ip:端口，例如：安装docker机器为 *192.168.1.102* ，映射的端口为 *9980* 端口，那么管理地址就是 *192.168.1.102:9980*，接下来按照以下流程进行登录学习

1. 打开网页后，点击 **添加用户**
2. 滑动到下面消息区和二维码区，耐心等待几秒钟
3. 消息区出现 **💠点此登录，五分钟有效☣️** ，二维码区出现二维码
    - 手机浏览器打开的：直接点击 **💠点此登录，五分钟有效☣️**  按钮，跳转到学习强国进行登录，点击多次不跳转的请换个浏览器试试。
    - 电脑浏览器打开的：在手机上打开**学习强国APP** -> 点击上方搜索框右边的**扫码**按钮，扫描电脑上的二维码进行登录，扫码后卡住的返回再扫一次。
4. 登录成功后，返回网页，等待一会或者点击刷新用户状态，页面会显示你的**UID**和**账户状态**等信息。
5.　手动点击**UID**开始学习
    - 你可以设置 `CRONTIME` 环境变量，当 *cron* 达到设定的时间，即可自动给学习。
    - 例如 `CRONTIME` 环境变量设置为 `25 */6 * * *` 每6小时于25分钟时运行一次，完成自动学习。

## **Q:** doker web 密码是
**A:** techxuexi techxuexi.js.org

内外穿透：
配合运行一个FRPC、花生壳等支持内网穿透docker，完成内外穿透。使用方法请自行搜索

> 搭配frps参考如下：

- 以下服务由 https://freefrp.net/ 所有者提供，若您不想将您的服务内容提供在此教程中，请联系我们。

1. 创建 *docker-compose.yml* 文件，内容参考如下
    ```yml
    version: "3.6"

    services:
        techxuexi-web:
            image: techxuexi/techxuexi-amd64:dev
            container_name: techxuexi
            restart: always
            volumes:
                - ./xuexi:/xuexi/user
            ports:
                - 9980:80
            shm_size: 2gb
            environment:
                - CRONTIME=5 22,0,8,9 * * *
                - Pushmode=6
                - ZhuanXiang=True

        frpc-techxuexi:
            image: snowdreamtech/frpc
            container_name: frpc-techxuexi
            restart: always
            # 开放frpc管理端口，便于在线配置文件
            ports:
                - 9981:9981
            volumes:
                - ./frpc-techxuexi/:/etc/frp/
            links:
                - techxuexi-web
    ```
2. 创建 *frpc-techxuexi* 文件夹，并在该文件夹中创建 *frpc.ini* 文件，参考如下：
    ```ini
    [common]

    server_addr = frp.freefrp.net
    server_port = 7000
    token = freefrp.net

    protocol = tcp
    pool_count = 5
    user = techxuexi

    ; frpc管理配置
    admin_addr = 0.0.0.0
    admin_port= 9981
    admin_user = admin
    admin_pwd = admin
    ; xuexi-web配置
    [http_xuexi]
    type = http
    subdomain = xuexi-web ;请修改此处
    local_ip = techxuexi-web
    local_port = 80
    # 鉴权,需要输入用户名和密码才能打开
    ; http_user = user
    ; http_pwd = passwd

    ; 以下为本机FRPC管理界面，如不需要请勿添加

    ; [http_admin_UI]
    ; type = http
    ; subdomain = xuexi-admin
    ; local_ip = localhost
    ; local_port = 9981

    ```
3. 执行 `docker-compose up -d` 
4. 打开 xuexi-web.frp.freefrp.net 即可访问您的网页控制台

> 建议自行搭建FRPS服务器以获得稳定服务， frp配置请参考：https://github.com/fatedier/frp/blob/dev/README_zh.md 

配合nginx可以进行更多操作：
- 如果需要设置登录验证请参考 https://www.baidu.com/s?wd=nginx%20登录认证
- 如果需要设置IP限制请参考 https://www.baidu.com/s?wd=nginx%20ip限制
# 其他说明

多账号：

方法一，一个群（钉钉，telegram）里拉多个人，定多个时，启动多次

方法二，多创建几个容器，一个容器一个人，给每个人配置推送登录链接。

其他没有固定下来的用法，请加群了解。


**[交流群地址及说明](https://github.com/TechXueXi/TechXueXi/issues/14)**

## Docker 如果发给你一个学习强国链接，不是让你下载，是让你登录，复制链接到学习#国 app，发给某个人，比如自己，再点击链接

退出登录，多个不同用户使用，删掉 user/cookie.json 文件

chrome crash 的原因是 docker 虚拟机共享内存不足,创建 docker 时设置 --shm-size="2g"

可参考 https://github.com/TechXueXi/TechXueXi/issues/82

https://stackoverflow.com/questions/30210362/how-to-increase-the-size-of-the-dev-shm-in-docker-container

也可以参考 https://t.me/techxuexi_notice/49
