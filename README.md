# 稻田云端控制台

## 打开方式

双击打开：

`outputs/rice_cloud_dashboard/index.html`

发布到 GitHub Pages 后，用手机 Chrome 打开网页。浏览器出现“安装到手机”按钮时点击即可作为独立 App 使用。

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

## 卫星地图和地块

地图页面支持：

- 标准地图 / 卫星地图切换
- 手机高精度定位
- 给 50 个从站逐个设置位置并拖动调整
- 点击地图或使用手机定位逐点绘制地块
- 编辑地块边界、名称、颜色及从站所属地块

首次使用需要在高德开放平台申请“Web端（JS API）”类型的 Key 和 Security JS Code，然后在地图页面底部填写。GitHub Pages 域名为：

`lichihuo.github.io`

地图配置会先保存到手机本地，并以 QoS 1 + Retain 发布到：

`rice/master001/map/state`

因此地图功能不需要重新烧录主站。卫星瓦片需要网络，本地保存的是地块、坐标和编辑数据。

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
