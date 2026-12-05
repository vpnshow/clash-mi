<a name="clash-mi-tutorial"></a>

# Clash Mi 使用教程

[查看 Eoht 原文](https://eoht.net/serve/antiwall/clash-mi)

**Clash Mi** 是一款基于 **Mihomo（Clash Meta）核心** 的代理客户端，界面简洁、操作直观，非常适合新手快速导入机场订阅并使用规则分流或全局代理。

<a name="clash-mi-get-subscription-url"></a>

## 获取订阅地址

登录机场用户中心，复制 **Clash/Mihomo 格式的订阅地址**。已安装 Clash Mi 时，可[新增配置并从剪贴板导入](#clash-mi-add-profile)。

复制地址前可关闭浏览器自动翻译，避免链接被改写。

✈️ **VPN机场套餐与价格比较** · [比较机场套餐](https://eoht.net/serve/airport/summary#vpn-airport-plan-comparison)

按价格、流量和套餐类型初筛，再进入详情核对线路、解锁与优惠。

<a name="clash-mi-download"></a>

## Clash Mi 客户端下载

<img src="https://i.eoht.net/logo/clashmi.webp" alt="" width="28"> [**Clash Mi**](https://github.com/KaringX/clashmi/releases)

基于 Mihomo 核心的轻量代理客户端，支持订阅导入、规则分流与隧道代理

| 核对项 | 说明 |
| --- | --- |
| 平台 | 本文讲 iOS/Android 手机端；按官方下载页选择系统 |
| 版本范围 | 截图为既有界面示例；本次未逐版本安装实测，菜单以当前发行版为准 |
| 导入格式 | Clash/Mihomo YAML 配置或兼容订阅；不是任意网页地址 |
| 权限 | 首次连接允许系统添加 VPN 配置；不要同时运行冲突的 VPN |

先导入配置并启用，再选择策略组节点、打开连接。平台下载与界面说明见 [Clash Mi 官网](https://clashmi.app/)，iOS 安装入口以官网指向的 App Store 为准。

> 建议优先下载 **最新正式版（Release）**

<a name="clash-mi-subscription-setup"></a>

## Clash Mi 添加订阅教程

<a name="clash-mi-add-profile"></a>

### 新增配置

打开 Clash Mi：

- 进入首页
- 点击 **我的配置**
- 点击右上角 **＋**

<img alt="Clash Mi 添加订阅" src="https://i.eoht.net/docs/20260102140626013.webp" width="300">

<a name="clash-mi-import-from-clipboard"></a>

### 选择「从剪贴板导入」

提前复制好你的机场订阅链接，然后选择：

**从剪贴板导入**

<img alt="Clash Mi 从剪贴板导入订阅" src="https://i.eoht.net/docs/20260102140653440.webp" width="300">

<a name="clash-mi-paste-subscription-url"></a>

### 粘贴订阅链接并填写备注

在配置页面中：

- **配置链接 / 内容**：粘贴订阅地址
- **备注**：随意填写（如「我的订阅」）
- 点击右上角 **✔ 保存**

<img alt="Clash Mi 粘贴订阅链接 &amp; 填写备注" src="https://i.eoht.net/docs/20260102140716364.webp" width="300">

<a name="clash-mi-import-complete"></a>

### 导入完成

看到提示后，点击 **确定** 即表示订阅导入成功。

<img alt="Clash Mi 导入成功" src="https://i.eoht.net/docs/20260102140747584.webp" width="300">

<a name="clash-mi-start-proxy"></a>

## 启动代理连接

<a name="clash-mi-return-home"></a>

### 返回主界面

点击左上角返回首页。

<img alt="Clash Mi 返回首页" src="https://i.eoht.net/docs/20260102140818878.webp" width="300">

<a name="clash-mi-enable-connection"></a>

### 开启连接

在首页进行以下操作：

- **代理模式**：先选择「规则」，核对配置中的分流规则和默认出口
- 打开右上角开关
- 首次连接允许系统 VPN 请求；“已连接”表示服务启动，仍需通过目标请求验证

<img alt="Clash Mi 开启连接" src="https://i.eoht.net/docs/20260102140840888.webp" width="300">

<img alt="Clash Mi 开启连接" src="https://i.eoht.net/docs/20260102140910068" width="300">

<a name="clash-mi-switch-nodes"></a>

## 节点切换方法

如果你的订阅包含多个节点：

1. 点击首页 **代理**
2. 进入节点列表
3. 选择需要使用的节点（如 🇭🇰 香港 / 🇸🇬 新加坡 / 🇺🇸 美国）

<img alt="Clash Mi 选择具体节点-1" src="https://i.eoht.net/docs/20260102140934220.webp" width="300">

<img alt="Clash Mi 选择具体节点-2" src="https://i.eoht.net/docs/20260102140952723" width="300">

<img alt="Clash Mi 选择具体节点-3" src="https://i.eoht.net/docs/20260102141113416.webp" width="300">

<a name="clash-mi-usage-tips"></a>

## 常见使用建议

- 📌 **日常使用**：规则模式
- 🚀 **全局代理**：用于对照排查，影响已进入核心的流量，不保证所有服务可用
- 🔄 **节点不通**：切换节点或更新订阅
- ⚡ **速度慢**：结合延迟、丢包与真实下载体验比较节点，地区标签本身不保证速度

<a name="clash-mi-connection-check"></a>

## 验证连接与排查

1. 在代理页确认实际使用的策略组已经选中节点；配置含多个策略组时，不要只修改一个与目标规则无关的组。
2. 打开目标网站，再到连接记录或内置面板中检查域名、匹配规则和出口。规则模式由配置决定，不会天然把境内外流量分好。
3. 导入报错时检查订阅是否过期、是否返回 HTML 登录页及 YAML 解析提示；链接能在浏览器打开不等于格式正确。
4. 有 VPN 图标却没有请求记录时，检查选中的配置、应用排除项及其他 VPN 冲突；有记录但失败时查 DNS、规则和节点日志。
5. 停用时关闭连接开关，再测试普通网络；更新配置前备份本地修改，避免远程配置覆盖自定义规则。
