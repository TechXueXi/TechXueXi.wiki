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

# Docker 参数

Docker 运行时添加`环境变量`，`端口映射`，`目录映射`等参数，可以实现程序的自定义功能。是 docker 的运行更符合您的个性需求。

## 参数列表

- `AccessToken` 机器人授权参数。具体方法参见下方 bot 指南
- `Secret` 机器人的授权密钥
- `Nohead` 无窗口模式 默认值`True`，Docker 不要修改此参数
- `Pushmode` 消息推送模式：

  > 0 不开启

  > 1 钉钉（仅支持消息推送）

  > 2 微信 (支持消息推送，支持模板推送，支持指令互动，支持子账号，不支持图片)

  > 3 Server 酱 (支持消息推送，支持图片推送)

  > 4 pluspush (支持消息推送，支持图片推送)

  > 5 Telegram Bot (支持消息推送，支持图片推送，支持指令交互，需要翻墙)

  > 6 WebPage (可视化界面互动)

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

学 xi 强国 App 注册的标识是`dtxuexi://`,看到这个链接，系统就会主动打开强国 APP，并传递后续的参数。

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

# Docker-compose 设置

在任意文件夹中创建`docker-compose.yml`文件、`user`文件夹，

```
version: '3.5'
services:
  xuexi:
    image: techxuexi/techxuexi-amd64:dev53
    container_name: xuexi
    restart: unless-stopped
    volumes:
       - ./user:/xuexi/user
    environment:
      - AccessToken=
      - Secret=
      - Pushmode=
      - CRONTIME=30 9 * * *
    build:
      context: .
      shm_size: '2gb'
    shm_size: '2gb'
```

根据个人需求修改 yml 文件，然后运行`docker-compose up -d`启动即可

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
2. 扫码登陆后，系统将会分配一个测试公众号，如下图![image](https://user-images.githubusercontent.com/91232777/139524259-5ec2fedf-6857-4c9c-ad68-cca23e5db299.png)
3. 下拉到`测试号二维码`，扫码关注公众号，**并给公众号发任意消息**
4. 成功后将看到你的微信号![image](https://user-images.githubusercontent.com/91232777/139524350-f99d6754-080d-4d93-8879-48868da3ee06.png)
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
2. 在【接口配置信息】中填入`URL`和第 1 步的`token`。![image](https://user-images.githubusercontent.com/91232777/139572541-42184b52-350c-4c49-b646-d763f16b715f.png)

   **图中 url 仅为参考，请以文档为准**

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

首先，给公众号发送 `/init` 初始化订阅号菜单,操作成功后等菜单出现，或者重新关注微信号，即可看到菜单，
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

# 其他说明

多账号：

方法一，一个群（钉钉，telegram）里拉多个人，定多个时，启动多次

方法二，多创建几个容器，一个容器一个人，给每个人配置推送登录链接。

其他没有固定下来的用法，请加群了解。

## Web 网页控制台

参考 telegram 需要打开端口映射

docker 指令

```sh


docker run \
  -e "AccessToken=***" \
  -e "Secret=***" \
  -e "ZhuanXiang=True" \
  -e "Pushmode=1" \
  -e "Scheme=https://techxuexi.js.org/jump/techxuexi-20211023.html?" \
  -v /volume1/docker/xuexi/user:/xuexi/user:rw \
  -d --name=techxuexi --shm-size="2g" \
  -p 9980:80 \
  techxuexi/techxuexi-amd64:latest

```

docker-config.yaml 配置

```yaml
version: '3.5'
services:
  xuexi:
    image: techxuexi/techxuexi-amd64
    container_name: xuexi
    restart: unless-stopped
    ports:
      - 9980:80/tcp
    volumes:
      - ./user:/xuexi/user
    environment:
      - Scheme=https://techxuexi.js.org/jump/techxuexi-20211023.html?
      - ZhuanXiang=True
      - Pushmode=6
      - CRONTIME=30 9 * * *
    build:
      context: .
      shm_size: '2gb'
    shm_size: '2gb'
```

**[交流群地址及说明](https://github.com/TechXueXi/TechXueXi/issues/14)**

## Docker 如果发给你一个学习强国链接，不是让你下载，是让你登录，复制链接到学习#国 app，发给某个人，比如自己，再点击链接

退出登录，多个不同用户使用，删掉 user/cookie.json 文件

chrome crash 的原因是 docker 虚拟机共享内存不足,创建 docker 时设置 --shm-size="2g"

可参考 https://github.com/TechXueXi/TechXueXi/issues/82

https://stackoverflow.com/questions/30210362/how-to-increase-the-size-of-the-dev-shm-in-docker-container

也可以参考 https://t.me/techxuexi_notice/49
