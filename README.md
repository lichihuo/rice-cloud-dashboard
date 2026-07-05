# 稻田云端控制台

## 打开方式

双击打开：

`outputs/rice_cloud_dashboard/index.html`

## 连接参数

- WebSocket：`wss://hf01777c.ala.cn-hangzhou.emqxsl.cn:8084/mqtt`
- 主题前缀：`rice/master001`
- 用户名：`lixing`
- 密码：填写 EMQX 访问控制里的 MQTT 密码

## 测试命令

网页连接成功后，先测试停止命令：

`CMD,SLOT=2,ACTION=STOP`

网页按钮会自动发布到：

`rice/master001/cmd`

网页会自动订阅：

`rice/master001/#`

## 云端修改名称和编组

新版本网页会发布配置命令：

`CFG,SLOT=1,NAME=东田水位,GROUP=东田,TYPE=sensor`

主站需要烧录支持 `CFG` 的新程序，收到后会保存到主站 Preferences，并回传该槽位 telemetry。

## 电机动作

- `OPEN`：伸出到底
- `CLOSE`：缩回到底
- `UP`：点动伸出 0.5 秒
- `DOWN`：点动缩回 0.5 秒
- `STOP`：中途停止
