# HK-Apple-Intelligence-Proxy-Ruleset

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**简体中文** | [English](README_EN.md)

专为**港版 iPhone（及其他适用 Apple 设备）**设计的 **Apple Intelligence（苹果智能）与 Siri 代理分流规则集**。
在不开启全局代理的前提下，仅将 Apple Intelligence、Private Cloud Compute（私有云计算）、Siri 及 Apple Relay / Mask 等关键域名精准分流至受支持的地区节点，兼顾国内日常应用直连速度与 Apple Intelligence 完整体验。
<img width="4824" height="2622" alt="Apple Intelligence Setting" src="https://github.com/user-attachments/assets/bee92aa9-fff0-4d9d-adc4-b7fe6903642f" />

> Proxy ruleset for enabling and using **Apple Intelligence** & **Siri** on Hong Kong iPhones and compatible Apple devices across Shadowrocket, Surge, Loon, Quantumult X, Clash / Mihomo / Stash, and sing-box.

> 原始规则集来源：[eth1ny/c7aff98bb593e527f71583429eeabec9](https://gist.github.com/eth1ny/c7aff98bb593e527f71583429eeabec9)

---

## 目录

- [应用场景](#应用场景)
- [前置条件与重要提示](#前置条件与重要提示)
- [规则文件与订阅链接](#规则文件与订阅链接)
- [各客户端使用说明](#各客户端使用说明)
  - [Shadowrocket（小火箭）](#1-shadowrocket小火箭)
  - [Surge](#2-surge)
  - [Loon](#3-loon)
  - [Quantumult X（圈 X）](#4-quantumult-x圈-x)
  - [Clash / Mihomo / Stash](#5-clash--mihomo--stash)
  - [sing-box](#6-sing-box)
- [规则包含范围](#规则包含范围)
- [常见问题（FAQ）](#常见问题faq)
- [License](#license)

---

## 应用场景

1. **港版 iPhone 在中国大陆日常稳定使用 Apple Intelligence**
   - 港版设备硬件本身未被国行政策锁定，但在大陆网络环境下直接连接会导致 Siri、Writing Tools（写作工具）、摘要、Genmoji、私有云计算（PCC）请求失败或无法激活。
   - 使用本规则集后，可保持**规则模式（分流模式）**日常挂起，微信、支付宝、国内视频等走直连，仅 Apple AI 相关流量走代理。

2. **首次开启 Apple Intelligence 卡在“正在准备 / 正在下载”**
   - 首次启用 Apple Intelligence 需要下载本地基础模型并向 Apple 服务器完成鉴权与区域校验，将规则集指向支持地区节点后可显著提高初始化成功率。

3. **多客户端 / 多设备统一分流**
   - 除最初的 **Shadowrocket（小火箭）** 外，本仓库已同步转换并维护 **Surge、Loon、Quantumult X、Clash / Mihomo / Stash、sing-box** 格式，方便 iPhone、iPad、Mac 及软路由统一配置。

---

## 前置条件与重要提示

> [!IMPORTANT]
> **切勿将本规则集指向“香港”或“中国内地”节点！**
> 建议使用 **美国、新加坡、日本、台湾** 等已开放 Apple Intelligence 服务的地区节点（推荐首选**美国节点**以获得最完整的功能支持）。

使用前请确认设备满足以下基础条件：
- **机型要求**：支持 Apple Intelligence 的硬件（如 iPhone 15 Pro / 15 Pro Max、iPhone 16 系列及更新机型，M 系列芯片 iPad / Mac）。
- **系统版本**：iOS 18.1+ / iPadOS 18.1+ / macOS Sequoia 15.1+。
- **地区与语言**：在「设置 -> Apple 智能与 Siri」中将语言与地区设置为当前系统支持 Apple Intelligence 的组合；若需在 Siri 中使用 ChatGPT 扩展，请同时将 OpenAI / ChatGPT 相关域名分流至支持地区节点。
- **规则顺序**：在代理客户端中，请将本规则集放在 `FINAL` / `MATCH` 及宽泛的 `APPLE` 直连规则**之前**，否则可能被默认 Apple 直连规则抢先命中而失效。

---

## 规则文件与订阅链接

| 客户端 | 类型 | 文件路径 | Raw 订阅地址 |
| :--- | :--- | :--- | :--- |
| **Shadowrocket** | 规则集 (`.list`) | [`rules/shadowrocket/apple-intelligence-hk.list`](rules/shadowrocket/apple-intelligence-hk.list) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/shadowrocket/apple-intelligence-hk.list` |
| **Shadowrocket** | 模块 (`.sgmodule`) | [`rules/shadowrocket/apple-intelligence-hk.sgmodule`](rules/shadowrocket/apple-intelligence-hk.sgmodule) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/shadowrocket/apple-intelligence-hk.sgmodule` |
| **Surge / 通用** | 规则集 (`.list`) | [`rules/surge/apple-intelligence-hk.list`](rules/surge/apple-intelligence-hk.list) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/surge/apple-intelligence-hk.list` |
| **Surge** | 模块 (`.sgmodule`) | [`rules/surge/apple-intelligence-hk.sgmodule`](rules/surge/apple-intelligence-hk.sgmodule) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/surge/apple-intelligence-hk.sgmodule` |
| **Loon** | 插件 (`.plugin`) | [`rules/loon/apple-intelligence-hk.plugin`](rules/loon/apple-intelligence-hk.plugin) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/loon/apple-intelligence-hk.plugin` |
| **Quantumult X** | 分流规则 (`.list`) | [`rules/quantumult-x/apple-intelligence-hk.list`](rules/quantumult-x/apple-intelligence-hk.list) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/quantumult-x/apple-intelligence-hk.list` |
| **Clash / Mihomo / Stash** | Classical 规则 (`.yaml`) | [`rules/clash/apple-intelligence-hk.yaml`](rules/clash/apple-intelligence-hk.yaml) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/clash/apple-intelligence-hk.yaml` |
| **sing-box** | Rule-set 源文件 (`.json`) | [`rules/sing-box/apple-intelligence-hk.json`](rules/sing-box/apple-intelligence-hk.json) | `https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/sing-box/apple-intelligence-hk.json` |

---

## 各客户端使用说明

### 1. Shadowrocket（小火箭）

**方式 A：直接添加远程规则集（推荐）**
1. 打开 Shadowrocket -> 底部 **配置** -> 点击当前正在使用的配置文件右侧的 `i` -> **编辑配置** -> **规则**。
2. 点击右上角 `+`，类型选择 **`RULE-SET`**。
3. **URL** 填入：
   ```text
   https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/shadowrocket/apple-intelligence-hk.list
   ```
4. **策略** 选择你指定的非香港/非内地代理策略组（例如 `PROXY` 或 `美国节点`）。
5. 长按该规则右侧拖动到**所有 `APPLE` 直连规则和 `FINAL` 规则之前**，保存即可。

**方式 B：直接编辑本地配置文件**
在 `[Rule]` 区块顶部（`FINAL` 和 Apple 直连规则之前）加入：
```ini
RULE-SET,https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/shadowrocket/apple-intelligence-hk.list,PROXY
```
*(若想自定义策略组名称，只需把末尾的 `PROXY` 改为你的策略组名即可。)*

**方式 C：通过模块安装**
在 Shadowrocket **模块** 页面点击 `+`，粘贴 `.sgmodule` 链接即可（注意：该模块默认指向名为 `PROXY` 的策略组）。

---

### 2. Surge

**方式 A：在配置中引用 `RULE-SET`（推荐，可自由指定策略组）**
在 Surge 配置文件的 `[Rule]` 区块顶部（Apple 直连规则与 `FINAL` 之前）添加：
```ini
RULE-SET,https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/surge/apple-intelligence-hk.list,AppleAI
```
*(请将 `AppleAI` 替换为你自己的策略组名称，如 `PROXY` 或 `US`。)*

**方式 B：安装 Surge 模块**
在 Surge 中安装模块，填入：
```text
https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/surge/apple-intelligence-hk.sgmodule
```
*(模块默认使用 `PROXY` 策略组。)*

---

### 3. Loon

**方式 A：一键安装插件（推荐）**
1. 打开 Loon -> **插件** -> 点击右上角 `+`。
2. 填入插件链接：
   ```text
   https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/loon/apple-intelligence-hk.plugin
   ```
3. 安装后在插件详情中将 `AppleAI` 策略直接绑定为你常用的美国/新加坡节点组即可。

**方式 B：作为远程规则订阅**
在 `[Remote Rule]` 中添加：
```ini
https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/surge/apple-intelligence-hk.list, policy=AppleAI, tag=Apple Intelligence, enabled=true
```

---

### 4. Quantumult X（圈 X）

在配置文件的 `[filter_remote]` 区块中添加（建议放在 Apple 直连远程规则之前）：
```ini
https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/quantumult-x/apple-intelligence-hk.list, tag=Apple Intelligence, force-policy=AppleAI, update-interval=86400, opt-parser=false, enabled=true
```
*(请将 `force-policy=AppleAI` 中的 `AppleAI` 改为你自己的策略组名称；开启 `force-policy` 后，规则行末尾的默认策略会自动被覆盖。)*

---

### 5. Clash / Mihomo / Stash

在配置文件的 `rule-providers` 与 `rules` 中添加：
```yaml
rule-providers:
  apple_intelligence_hk:
    type: http
    behavior: classical
    url: "https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/clash/apple-intelligence-hk.yaml"
    path: ./ruleset/apple_intelligence_hk.yaml
    interval: 86400

rules:
  # 请确保此条规则位于 GEOSITE,apple / MATCH 等直连或兜底规则之前
  - RULE-SET,apple_intelligence_hk,AppleAI
```
*(请将 `AppleAI` 替换为你的目标代理组名称。)*

---

### 6. sing-box

在 `route.rule_set` 与 `route.rules` 中引用（适用于支持 JSON 源规则或自行编译 `.srs` 的配置）：
```json
{
  "route": {
    "rule_set": [
      {
        "tag": "apple-intelligence-hk",
        "type": "remote",
        "format": "source",
        "url": "https://raw.githubusercontent.com/eth1ny/HK-Apple-Intelligence-Proxy-Ruleset/main/rules/sing-box/apple-intelligence-hk.json",
        "download_detour": "proxy"
      }
    ],
    "rules": [
      {
        "rule_set": "apple-intelligence-hk",
        "outbound": "AppleAI"
      }
    ]
  }
}
```
> 若你的 sing-box 客户端仅接受二进制 `.srs` 规则集，可先拉取本仓库 `rules/sing-box/apple-intelligence-hk.json` 并执行 `sing-box rule-set compile apple-intelligence-hk.json` 生成 `.srs` 后使用。

---

## 规则包含范围

当前共收录 **26 条核心规则**（12 条精确域名 `DOMAIN`、13 条域名后缀 `DOMAIN-SUFFIX`、1 条关键词 `DOMAIN-KEYWORD`），主要覆盖：
- **Siri 与 Apple Intelligence 接口**：`guzzoni.apple.com`、`api-siri-prod.apple.com`、`seed.siri.apple.com`、`smoot.apple.com`、关键词 `siri`
- **Private Cloud Compute / Apple Relay / Mask**：`apple-relay.*`、`mask*.apple-dns.net`、`mask*.icloud.com`、`cp4.cloudflare.com`、`apple-carry-relay.cloudflare.com`
- **Apple 位置与状态检测辅助**：`gspe1-ssl.ls.apple.com`、`ls.apple.com`、`gateway.icloud.com`、`probe.icloud.com`、`metrics.icloud.com`、`wps.apple.com`、`apps.mzstatic.com`

---

## 常见问题（FAQ）

1. **为什么按教程配置了规则，还是提示不支持 Apple Intelligence？**
   - 检查规则顺序：你的配置里大概率有一条自带的 `APPLE` 直连规则（如 `GEOSITE,apple,DIRECT` 或 `RULE-SET,...,DIRECT`）排在本规则集**前面**，导致请求被直连拦截。请务必把本规则集移到最上方。
   - 检查节点地区：确认该规则集绑定的不是香港、中国内地或受限地区节点。
   - 重启尝试：修改分流规则并切换节点后，建议开关一次飞行模式或重启 iPhone，使系统重新拉取配置状态。

2. **国行 iPhone 用这套规则能开启 Apple Intelligence 吗？**
   - 本规则集仅解决**网络链路与地区分流**问题，面向的是硬件本身支持、但受限于当前网络环境的设备（如港版、美版、日版、台版等）。

3. **开启规则后会影响日常国内 App 或 iCloud 照片同步速度吗？**
   - 不会。规则仅精准命中 Siri、Apple Relay/Mask 与位置检测等少数域名，其余 Apple 服务（App Store 下载、iCloud 备份、国内应用）仍按你原本的直连/分流规则运行。

---

## License

本项目基于 [MIT License](LICENSE) 开源，欢迎提 Issue 或 Pull Request 补充更多有效域名与客户端适配。
