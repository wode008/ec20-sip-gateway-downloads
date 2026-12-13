# EC20 SIP Gateway

**把 EC20 模块接入 Linux NAS，通过手机 App 或 SIP 电话机接打手机号码。**

EC20 SIP Gateway 是运行在 Linux 主机上的家庭电话网关。它通过 EC20 模块和 SIM 卡接入蜂窝网络，再通过 SIP 连接手机或桌面话机，并提供网页后台管理设备、电话记录和短信。

软件可免费使用。已有兼容模块的用户可以自行部署；软件包面向 Linux x86_64 和 ARM64 设备，提供离线安装方式。

## 网页管理后台

**设备总览**

![设备总览](docs/images/overview.png)

<details>
<summary>查看更多后台截图</summary>

**通话记录**

![通话记录](docs/images/calls.png)

**短信**

![短信](docs/images/sms.png)

**设备与线路**

![设备与线路](docs/images/device.png)

**系统设置**

![系统设置](docs/images/settings.png)

**公网通话与服务连接信息**

![公网通话与服务连接信息](docs/images/connections.png)

**运行日志**

![运行日志](docs/images/logs.png)

</details>

## 功能介绍

- **接打电话**：通过 EC20 的 SIM 卡拨打和接听普通手机号码，可使用手机 SIP App 或 SIP 话机通话。
- **网页管理**：查看模块、SIM 卡、蜂窝网络、SIP 注册状态、通话记录及运行日志。
- **短信收发**：在网页后台查看和发送短信；兼容客户端可通过 SIP MESSAGE 收发基础文本消息。
- **局域网与公网通话**：默认用于局域网。远程通话可配置公网地址和局域网网段，并按网络环境设置 SIP 与 RTP 的 UDP 转发。
- **容器化部署**：通过 Docker 和 Compose 运行，支持 x86_64（amd64）及 ARM64（arm64），并提供离线安装包。

当前版本面向**单模块、单路蜂窝通话**。手机锁屏时的来电表现取决于 SIP 客户端的后台注册或推送能力，以及客户端与网关之间的网络连通性。

## 工作方式

```text
外部手机 ←→ 蜂窝网络 ←→ SIM 卡 + EC20 ←→ Linux NAS
                                           ↕ SIP
                                    手机 App / SIP 电话机
                                           ↕
                                       网页管理后台
```

容器中运行 Asterisk、EC20 驱动和网页管理服务。SIP 客户端使用后台设置的账号连接网关。

## 硬件与环境要求

- Linux 主机，架构为 `x86_64`（amd64）或 `aarch64`（arm64）。
- Quectel EC20 模块通过 USB 接入主机；已验证 EC20F（EC20CEFAG 系列）。具体可用性还取决于固件、语音能力、接口布局和运营商网络。
- 安装工具当前支持识别 USB ID `2c7c:0125`，并按接口布局配对 AT 控制口和音频口；其他型号或接口布局需要单独确认。
- SIM 卡需开通所需的语音和短信服务，且模块能在当地运营商网络注册。
- 主机需安装 Docker Engine、Docker Compose v2、Python 3.8 或更新版本，并具备运行 Docker 的权限。
- 建议预留至少 2 GB 磁盘空间。

离线安装包不包含 Docker、Compose、Python 或主机 USB 驱动。默认服务端口为网页管理 TCP 8080、SIP UDP 5060 和 RTP UDP 10000–10049。

### 硬件选购

以下为项目维护者的商品，使用闲鱼 App 扫描图片中的二维码即可查看商品详情。已有兼容模块的用户可以自行使用。

<table>
  <tr>
    <th>EC20 模块</th>
    <th>EC20 家庭 SIP 网关</th>
  </tr>
  <tr>
    <td align="center"><a href="docs/images/ec20-module-xianyu.jpg"><img src="docs/images/ec20-module-xianyu.jpg" alt="EC20 模块商品及闲鱼二维码" width="280"></a></td>
    <td align="center"><a href="docs/images/ec20-gateway-xianyu.jpg"><img src="docs/images/ec20-gateway-xianyu.jpg" alt="EC20 家庭 SIP 网关商品及闲鱼二维码" width="280"></a></td>
  </tr>
</table>

## 下载与安装

前往 [GitHub Releases](../../releases/latest) 下载适合设备架构的安装包：

- `linux-amd64`：x86_64 主机
- `linux-arm64`：ARM64 主机

1. 将 EC20 模块、天线和已开通服务的 SIM 卡接到 Linux 主机。
2. 下载对应架构的离线包，复制到主机并解压。
3. 进入解压目录，运行 `python3 install.py`，按提示选择模块并填写主机局域网地址。
4. 打开安装程序显示的网页后台地址，创建管理员并设置 SIP 账号。
5. 在手机 App 或 SIP 话机中填写账号、密码、网关地址和 UDP 端口 5060；注册成功后测试呼入、呼出和双向声音。

完整安装步骤和故障排查请查看离线安装包内的说明文档。GitHub Releases 页面会显示每个安装包的 SHA256 摘要，可用于校验文件完整性。

## 常见问题

**模块未连接怎么办？** 检查模块供电、USB 线、主机串口驱动、设备权限和容器设备映射。若拔插后设备号变化，按安装包内的说明重新检测模块。

**注册成功但通话没有声音？** SIP 信令和 RTP 音频都必须可达。公网或内网穿透场景下，请核对公网地址、SIP UDP 端口以及 RTP UDP 10000–10049 的转发配置。

**手机锁屏后能收到来电吗？** 这取决于 SIP 客户端的后台注册或推送方式和网络环境，部署后请实际测试。

遇到问题时，请提供软件版本、主机架构、模块型号、操作步骤及相关日志。分享日志前，请移除 SIP 密码、电话号码、SIM 卡和设备标识等敏感信息。
